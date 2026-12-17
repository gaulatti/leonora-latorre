# Leonora Latorre historical site

This repository preserves a condominium website written in 2013. Prices,
contact information, names and operational notices describe the historical
site; they are not current condominium information.

It is published at <https://leonora.archive.gaulatti.com/>.

The original AngularJS, Bootstrap, jQuery, Leaflet and PDFObject dependencies
are committed. There is no npm install or compilation step. Gallery images are
stored locally. Google Fonts and OpenStreetMap tiles still use HTTPS; navigation
must remain usable if those external services are unavailable.

## Local preview

```bash
python3 -m http.server 8000
```

Open <http://localhost:8000/>. Hash routes keep navigation on the root document;
governance documents are served from `files/`.

## Deployment

Every push to `master` runs `.github/workflows/deploy.yml`, as with every other
frontend: it syncs the site files straight to S3 (there is no build) and
invalidates CloudFront, with the shared GitHub Actions user. Macondo owns the
bucket, distribution, certificate and DNS. The workflow reads four repository
secrets: `AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY` (the shared GitHub
Actions user), `S3_BUCKET` (`MacondoStackLeonoraArchiveBucketName`) and
`DISTRIBUTION_ID` (`MacondoStackLeonoraArchiveDistributionId`).
