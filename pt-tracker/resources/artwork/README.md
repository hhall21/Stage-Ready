# Stage-Ready artwork

The four WebP images were generated for Stage-Ready using OpenAI ImageGen.
They are decorative and contain no client uploads.

- `strength.webp` appears at the top of the homepage.
- `backstage-powerlifter.webp` shows a lifter waiting behind the curtain in
  **How it works** and on the sign-in screen.
- `powerlifting-trophy.webp` and `bodybuilding-trophy.webp` illustrate the
  respective coach plans.

Vite bundles these public assets through [athlete-images.ts](../js/lib/athlete-images.ts).
Keep private client poses in protected upload storage. Only add third-party
photographs with a recorded redistribution licence and any required permission.

The display typeface is Alumni Sans, distributed under the
[SIL Open Font License 1.1](../fonts/alumnisans-OFL.txt). The Laravel Vite
plugin supplies Instrument Sans for body text.
