# Amorette invitation preview

This Next.js project serves the authorized [Amorette snapshot](https://amorette.framer.website/) at its root. The document and its browser assets are stored locally. The preview uses the published layout and animation runtime.

## Run locally

Requires Node.js 20.9 or later.

```sh
npm ci
npm run dev
```

Open [http://127.0.0.1:3000](http://127.0.0.1:3000).

The earlier hand-built invitation draft is available at `/editorial-preview`.

## Layout

- `reference/amorette.html` contains the captured document.
- `public/_amorette/` contains the localized image variants, fonts, and published runtime.
- `app/route.ts` serves the document and limits browser resource requests to the local origin.

The local preview uses the couple and family details from the physical invitation and links to the venue using the supplied Google Maps URL. The couple’s sepia illustrations are based on the supplied photograph.

The countdown uses 12:30 pm IST, the first time printed on the card. It reads the target from the `datetime` attribute on the `<time>` element in `reference/amorette.html`. Update that attribute and the visible date together if the countdown target changes.

## Checks

```sh
npm run lint
npm run typecheck
npm run build
```

## Editorial draft image credits

- Cover portrait by Denisa-Elena Ficau. [Unsplash](https://unsplash.com/photos/newlyweds-holding-hands-in-a-garden-at-sunset-inN_Iz6mrwY)
- Story photo by Jaakko Perälä. [Unsplash](https://unsplash.com/photos/a-bride-and-groom-walking-down-a-dirt-road-jcJc5cpD8XE)
- Garden by Stefano Aliverti. [Pexels](https://www.pexels.com/photo/scenic-view-of-lenno-villa-garden-in-italy-32380684/)
- Jasmine illustration from Louisa Anne Meredith’s 1836 *The Romance of Nature*. [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:TheRomanceOfNature_0154.jpg)
