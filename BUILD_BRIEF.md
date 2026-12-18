# BEYOND product acceptance brief

This repository is the source of truth for the standalone BEYOND prototype. Do not replace it with a generic travel template or remove working workflows to simplify the build.

## Product thesis

Places are words that show, but don't tell. BEYOND helps visitors discover Al Dhafra through destinations, local businesses, community participation and verified in-person experiences. The passport is the memory layer connecting discovery to real-world participation.

## Product loop

Discover a place or maker → plan a visit → experience it in person → an approved staff member verifies the visit → a stamp is issued → the stamp opens its story → the visitor may leave optional anonymous feedback → businesses learn from verified feedback → visitors discover what to explore next.

## Interface and visual rules

- Home is a concise welcome and passport-progress screen. Do not put business listings, business categories, youth opportunity cards or destination cards on Home. Navigation actions may link to those dedicated sections.
- Businesses opens a category grid first. A category opens its own filtered listing page; a business opens its own profile. Do not show a flat, mixed business catalogue on Home. Public listings must be admin-approved.
- Youth opportunities live only on the Youth page and must be open/approved before appearing publicly. Discovery destinations live only on the Discovery page. Keep these sections independent and easy to navigate.
- Visitor mobile navigation has five destinations: Home, Discover, Businesses, Youth and Passport. The BEYOND Guide is a separate floating action, not hidden in a menu. Profile is accessible from the top account control.
- Visual direction: warm creamy ivory, deep burgundy, genuine muted palm green, quiet neutrals, and restrained gold accents. Avoid a desert-yellow dominant palette. Use DM Sans for English and Noto Sans Arabic for Arabic. Keep the palette visually grounded: creamy ivory paper, strong heritage burgundy, a clearly visible palm green, charcoal, and restrained muted-gold accents.
- Passport: an intentional booklet, not one long grid. The seeded catalogue starts with 12 items (six destination stamps and six business stamps), arranged across a cover and page-by-page destination/business records. Locked stamps remain as faint outlines in fixed positions; claiming unlocks the existing tile without duplication. Newly submitted businesses receive a custom stamp slot only after admin approval. A new visitor starts at 0/12; the separate showcase mode has clearly fictional sample history. No decorative emoji.
- Seeded demo catalogue: retain the six illustrative business profiles; do not invent additional businesses. Youth role concepts may demonstrate hosting/guiding, storytelling/photography, visitor/event support, creative participation and youth-business support, all explicitly labelled as demo concepts rather than real vacancies.
- The Guide is a curated bilingual prototype, not a live generative AI product. It should handle common greetings and product questions naturally, submit suggestion prompts immediately, and state when it lacks a reliable answer rather than improvising.

## Roles

- Visitor: discover, save places, use guide, view passport, receive stamps, give feedback only after a verified stamp in production.
- Business owner: request approval, manage own business profile and offerings, view aggregate feedback without visitor identity.
- Youth participant / youth-led business: request role and business review; opportunities are supervised, age-appropriate and require guardian/supervisor steps where required.
- Staff / ambassador: approved staff can verify a visitor in person and issue eligible stamps through a secure server-side flow.
- Admin: approve roles, businesses, offerings, experiences, opportunities and stamp templates; review audit trail.

A single person may hold multiple approved roles. Never allow a client-side role selector to grant real permissions.

## Non-negotiable safeguards

- No continuous location tracking, facial recognition, visitor-to-visitor messaging or unrestricted adult-to-minor messaging.
- Guardian consent is not inferred from a checkbox. Record it only through a real approved process.
- Do not expose phone/email to business users unless a visitor explicitly opts in through a safe approved process.
- No remote stamp issuance. Short-lived signed tokens, replay protection, rate limits and server-side role checks are required in production.
- Keep demo listings, sample opportunities, sample prices and sample analytics clearly labelled. Never invent local partners or claims.

## Definition of done for the prototype

Every visible navigation item and primary action has a meaningful outcome. Forms validate required fields. Modals can close. Search and filters update results. The passport stamp memories open on tap. Role switching changes the demo workspace. Demo state survives refresh and can be reset. Arabic toggles RTL. Mobile layouts remain usable. Build/typecheck errors must be resolved before a production claim.


## Destination gallery and business stamp studio acceptance

- Every seeded destination has a multi-image gallery with an accurate live photo counter, previous/next controls, selectable thumbnails, captions and attribution/source links. Gallery controls must work in the destination detail view; the card counter must use the same gallery array.
- Business submission requires the business name, Arabic name, category, area, short description and first product price. The owner can customize a stamp without drawing: choose a template and shape, select a coordinated palette or individual ink/accent colors, edit curved ring text and center mark, and choose a border style. The preview updates immediately.
- The saved business stamp design is reused in the business profile and on the stamp issued through the local staff demo. Existing business owners can reopen the designer. Pending business drafts do not appear publicly or enter the visitor passport until admin approval.
- The final restored visual system is defined in the Visual refinement section below; keep its warm ivory, burgundy, palm, gold, terracotta and slate accents balanced rather than using a single dominant colour.
- The passport uses a cover plus page-by-page destination and business stamp sections, with working previous/next and page-dot navigation. Keep the pages uncluttered and stamps in fixed positions.
- Current typography is DM Sans (English) and Noto Sans Arabic. The color palette is creamy ivory, heritage burgundy, deeper palm green, charcoal, muted gold and restrained terracotta; do not revert to the earlier pale sage/desert-yellow treatment.

## Current implementation boundary

Destination galleries, stamp designs and passport pages run from local demo data/browser storage. The six original fictional demo businesses remain unchanged. No live authentication, cross-device synchronization, secure QR redemption or backend persistence is implied by these features.


## Visitor photo memories and destination gallery requirements

- Every destination gallery item must identify the destination accurately, use a distinct image URL, and include a caption, credit and source-page URL. Do not reuse a Liwa photo in a Tal Moreeb or Madinat Zayed gallery. Do not pad a gallery with duplicate or generic stock imagery.
- A broken remote image must not silently fall back to another place's hero photo. Show a clear unavailable-image state and retain the source link.
- When a visitor opens a collected passport stamp, allow an optional personal visit photo from the device camera or photo library and an optional caption. The memory is keyed to the unique stamp ID. The demo stores the image locally in IndexedDB only; it is not a cloud upload or cross-device account sync. A future production implementation must connect it to the authenticated visitor account with private access controls.

## Visual refinement

Restore the earlier heritage palette for the final pass: warm ivory, heritage burgundy, palm green, muted gold, terracotta and desert slate. Distribute the palette across major cards and components rather than making one accent dominate. Keep surfaces readable and avoid a yellow-heavy cream, washed-out sage, or a single-colour wash.

### Destination photo attribution and production-use note
Destination gallery entries include a photographer/organization credit and a link to the source page. Wikimedia Commons images must be used in accordance with the individual file page's license and attribution requirements (including ShareAlike where applicable). Images published by official tourism, government, WAM, or Aletihad sources are attributed for prototype reference; attribution alone does not grant reuse permission. Obtain permission or replace those images with appropriately licensed assets before public production launch.


## Final product-photo and feedback acceptance

- Every seeded product and experience has its own bundled illustrative image and a distinct icon treatment; images must load without relying on a third-party image host.
- Business owners can replace each product/experience image from the catalogue. The demo resizes and stores the image locally, then uses it in the business detail view. A production implementation must use authenticated storage and server-side ownership checks.
- The business feedback workspace displays each individual response and rating, category averages, the most-mentioned positive theme, the most repeated improvement theme, and a suggested action.
- Sample feedback must be labelled as demonstration content. The local theme matcher is an AI-style demonstration only, not a live AI integration; production AI summaries require an actual server-side model integration, privacy controls and validation.
