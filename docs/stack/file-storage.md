# File Storage

**Decision:** S3 with presigned URLs for uploads, two buckets (public + private).

## Architecture

### 1. Public bucket + CloudFront CDN

- Event images (used in preview cards)
- Campaign logos, banners
- Public downloadable assets (flyers)
- CloudFront CDN for fast global delivery

### 2. Private bucket

- Training materials (PDFs, docs)
- Role checklists
- Volunteer credentials (medic certs, legal observer proof)
- Announcement attachments (workspace-only)
- Access via presigned URLs (short-lived, user-specific)

## Upload mechanism: Presigned URLs

Client requests presigned URL from API → Uploads directly to S3 → Saves file key to database

### Why presigned URLs over proxy upload

- **Scalable:** No Lambda payload limits (6MB sync, 250MB async), S3 handles any file size
- **Cheap:** No Lambda execution costs for uploads, just S3 PUT ($0.005 per 1000 requests)
- **Fast:** File doesn't pass through Lambda, direct to S3

## Upload flow

```ts
// 1. API route generates presigned URL
export async function POST(request: Request) {
  const { filename, contentType, isPublic } = await request.json()

  const bucket = isPublic ? process.env.PUBLIC_BUCKET : process.env.PRIVATE_BUCKET
  const key = `uploads/${userId}/${Date.now()}-${filename}`

  const command = new PutObjectCommand({
    Bucket: bucket,
    Key: key,
    ContentType: contentType,
  })

  const uploadUrl = await getSignedUrl(s3Client, command, { expiresIn: 300 })
  return Response.json({ uploadUrl, fileKey: key })
}

// 2. Client uploads directly to S3
await fetch(uploadUrl, {
  method: 'PUT',
  body: fileBlob,
  headers: { 'Content-Type': 'image/jpeg' }
})

// 3. Save fileKey to database
await db.insert(events).values({ title: 'Event', imageUrl: fileKey })
```

## Download flow (private files)

```ts
// Generate short-lived presigned download URL
const command = new GetObjectCommand({
  Bucket: process.env.PRIVATE_BUCKET,
  Key: fileKey
})

const downloadUrl = await getSignedUrl(s3Client, command, { expiresIn: 300 })
return Response.json({ downloadUrl })
```

## File validation

- **Client-side:** File type (images, PDFs), size limits (5-10MB)
- **Server-side:** Content-Type check, file size validation
- **No virus scanning for MVP** (expensive, overkill unless handling untrusted uploads at scale)

## Image optimization

Next.js `<Image>` component with CloudFront remote pattern:

```ts
// next.config.js
module.exports = {
  images: {
    remotePatterns: [
      {
        protocol: 'https',
        hostname: cdn.domain, // CloudFront domain
      }
    ]
  }
}
```

## SST configuration

```ts
const publicBucket = new sst.aws.Bucket("PublicFiles", {
  public: true,
  transform: {
    bucket: {
      cors: [{
        allowedHeaders: ["*"],
        allowedMethods: ["GET", "PUT", "POST"],
        allowedOrigins: ["*"],
        maxAge: 3000
      }]
    }
  }
})

const privateBucket = new sst.aws.Bucket("PrivateFiles")

const cdn = new sst.aws.Cdn("CDN", {
  origins: [{ domainName: publicBucket.domain }]
})

const web = new sst.aws.Nextjs("Web", {
  link: [publicBucket, privateBucket, cdn]
})
```

## File size limits

- Event images: 5MB max
- PDFs (training materials): 10MB max
- Credentials: 5MB max

## Cost estimate

- S3 storage: $0.023/GB/month (first 50TB)
- S3 PUT requests: $0.005 per 1000
- CloudFront data transfer: $0.085/GB (first 10TB/month)
- **Realistic MVP cost:** < $5/month for storage + bandwidth

## Alternatives considered

- **Proxy upload through Lambda:** Simpler client code, but Lambda payload limits (6MB), slower, more expensive. Rejected because presigned URLs scale better.
- **UploadThing:** Drop-in file upload library with UI components. Free tier (2GB storage/bandwidth), $10/month after. Rejected because files stored in their S3 (vendor lock-in), not cost-effective when we're already on AWS.

---

**Related:**
- [Infrastructure](./infrastructure.md) for SST and AWS setup
- [Frontend](./frontend.md) for Next.js image optimization
