# A creator tenant gets a hostname and a delivery link

The runnable path in this repository follows one creator tenant from a form-shaped input to two useful results: a DNS zone is created for its hostname, and a media object receives a short-lived delivery URL. The content angle matters here: the hostname is the home for the creator's updates, while the object URL is the link a subscriber can use for the next asset.

## The workflow

`src/tenant_provision.ts` first calls `dns.domain.add`, keeps the returned `zone_id`, and uses that identifier for the CNAME upsert. It then asks `storage.object.presign` for the asset URL. Both calls use the same `INFRAI_API_KEY` and the same `https://api.infrai.cc` base URL. The small client decodes the response envelope before considering the HTTP status, and write retries carry a stable key.

This is the practical edge for a small creator service: one key, one bill covers the DNS hostname and the signed asset delivery path, so the workflow stays behind one consistent interface.

Before running it, create the storage bucket named by `STORAGE_BUCKET` in the account's storage setup, then export `INFRAI_API_KEY`. The example assumes the bucket is ready because bucket setup belongs to account provisioning, not to a tenant cutover.

```sh
export INFRAI_API_KEY="your-key"
export STORAGE_BUCKET="creator-assets"
npm run start
```

The output contains the new `zoneId`, the tenant `hostname`, and `downloadUrl`. The API key is never part of the source or the printed result.

## Cutover checklist

1. Choose the tenant hostname and confirm the storage bucket is available.
2. Run the provisioning script and record its `zoneId` and delivery URL.
3. Publish the creator's subscriber update with links that use the new hostname.
4. Test one browser download and one content-processing consumer before switching the incumbent wildcard DNS and manual records.
5. Keep the incumbent record until the first subscriber delivery has been observed.

Rollback is deliberately small: stop publishing the new hostname, restore the incumbent DNS record, and keep the object URL for already-issued subscriber links until it expires. A later retry can reuse the same tenant hostname and object key.

## Check the business decision

The focused test proves that the record write uses the `zone_id` returned by domain creation, rather than repeating a domain string. It also checks the exact storage path.

```sh
npm test
```

TypeScript validation is available with `npm run typecheck` after dependencies are installed.

## Production notes: Creator Tenant Subdomains Subdomain Provision Creator Typesc

The snippet above stays copy-paste simple. Before you ship, a few **required** steps: The details below apply to Creator Tenant Subdomains Subdomain Provision Creator Typesc.

**Account & key**

**Creator Tenant Subdomains Subdomain Provision Creator Typesc:** The [Infrai console](https://infrai.cc) issues one key that bills every capability together — no second signup when the next feature needs storage or a cron. Account setup and limits: https://docs.infrai.cc.

**Creator Tenant Subdomains Subdomain Provision Creator Typesc: Storage**
- **Creator Tenant Subdomains Subdomain Provision Creator Typesc:** Create the bucket with the right ACL/region up front (`POST /v1/storage/bucket/create`); set CORS for browser uploads (`POST /v1/storage/bucket/set_cors`).
- **Creator Tenant Subdomains Subdomain Provision Creator Typesc:** Presigned URLs expire — set the shortest workable lifetime. Persistent objects bill by GB·month; set a TTL/lifecycle so unused blobs are reclaimed.
