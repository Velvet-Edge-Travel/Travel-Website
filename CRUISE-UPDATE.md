# Cruise quote update — 30 December 2026

Cruise holiday is now a holiday type. Cruises can also be enabled alongside flights, hotels, transfers and other services. Use + Add cruise, or choose Cruise in Add to the journey.

Cruise fields cover the cruise line, ship, route, dates, cabin/deck, board basis, ports of call, inclusions, taxes/port fees, gratuities and booking/cancellation notes. Existing image galleries, website links, visibility, ordering and pricing controls apply. Drafts preserve cruise entries. The client quote and price tracker recognise them.

Enter a cruise fare only once. Taxes/port fees and gratuity description fields are explanatory: include those costs in the base fare or add a separate priced entry where payable separately. Information-only itinerary entries do not add to totals. Customer instalments remain separate from supplier costs.

## Update GitHub without publishing

1. Extract the matching Cruise Update ZIP to a normal folder.
2. Open the existing repository for the matching brand. Use The VE Collection files for that brand; use Velvet Edge Travel files for the original brand.
3. Choose Add file > Upload files. Upload quote-template.html, quote-builder.js and tracker-core.js into the same repository folder that currently contains quote-template.html (normally the root). Replace the existing versions together. If tracker-core.js is not yet in your repository, it is only used by the separate price tracker; adding it does not install the whole tracker.
4. Commit with the message: Add cruise quotes and tracker support.
5. Leave repository privacy and GitHub Pages settings as they are. This update does not require a custom domain or publishing change. If Pages is already enabled, a commit to its publishing branch may trigger deployment; use a separate branch if you want to review first.
6. For the original local project, copy these same files into C:\Users\Adarsh Shah\OneDrive\Documents\Default Project, replacing the corresponding existing files after keeping a backup. The original folder was inspected but was not modified by this update.
7. Reopen quote-template.html, refresh the browser, select Cruise holiday, then Add cruise. Review a preview before sharing.

Do not upload client drafts, vouchers, payment records or exported customer quotes into a public repository. The source update contains no customer bookings.

## Verification

Local Edge browser checks passed for the VE Collection source, its local-preview copy and the staged Velvet Edge update: selecting Cruise, editing fields, automatic per-person pricing and markup, summary/rendered content, client snapshot export, JSON draft reload, older drafts without cruises, section disable/re-enable, tracker extraction/reconciliation and repeat-import protection. Example: 2 travellers at GBP 1,000 with 10% markup totals GBP 2,200. Existing voucher builders already have a Cruise option and were left unchanged. No GitHub changes or deployment were performed.
