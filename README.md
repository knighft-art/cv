# Han-Yup Yum, Ph.D.

Personal academic curriculum vitae site for Han-Yup Yum, Ph.D. This is not a ChamomileGrey project.

**Live site:** https://hanyupyum-founder.chamomilegrey.workers.dev

The PDF is the source of truth. The landing page keeps a heading with View and Download, then shows high-resolution images of that official PDF in the same layout. Do not retypeset, rewrite, or replace the PDF with HTML body text.

## What is published

| URL | File | How it is served |
| --- | --- | --- |
| `/` | `public/index.html` | Heading, View, and Download, then four stacked page images of the official CV |
| `/pages/cv-page-N.webp` and `/pages/cv-page-N-2x.webp` | `public/pages/` | Page images rendered from the official PDF at 110 DPI and 220 DPI |
| `/cv.pdf` | `public/cv.pdf` | `application/pdf`, inline |
| `/Han-Yup_Yum_Ph.D._CV.pdf` | `public/Han-Yup_Yum_Ph.D._CV.pdf` | `application/pdf`, download |

`public/cv.pdf` and `public/Han-Yup_Yum_Ph.D._CV.pdf` are byte-for-byte copies of the official CV. When the CV changes, replace both files with the same new PDF, regenerate the page images from that file, and keep the original PDF unmodified except for that replacement.

## Deploy

This repository is a Cloudflare Workers static-asset site (not Pages). The Worker name is `hanyupyum-founder`, `workers_dev` is enabled, and there are no bindings, secrets, or telemetry. The public address is https://hanyupyum-founder.chamomilegrey.workers.dev.

After merging to `main`, publish from a checkout of that branch:

```sh
npx wrangler deploy
```

Deployment is manual. This repo does not configure GitHub Actions.

Local preview:

```sh
npm install
npm run dev
```


## Contact details on the public CV

As of 12/6, 한엽 chose to show his home address and phone number on the public CV. Referee and recommender emails stay excluded.

## Rights

All rights reserved.
