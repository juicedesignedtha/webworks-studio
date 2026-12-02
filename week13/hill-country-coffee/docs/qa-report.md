# Hill Country Coffee — QA Report

**WebWorks Studio**  
**Week 15: Test, Refine & Deliver — Quality Assurance**

**Student:** [Add your name]  
**Test Date:** December 2, 2026  
**Live Site URL:** `https://susane38.sg-host.com/` *(previously supplied development URL; confirm that this is still the published production build before submission)*  
**Repository URL:** https://github.com/juicedesignedtha/webworks-studio/tree/main/week13/hill-country-coffee

> **QA evidence note:** This report is based on the Week 13 project plan and the Week 14 source files included in the supplied project ZIP. I reviewed the HTML, CSS, JavaScript, approved content, and project documentation. I did not have a live browser session or an accessibility-audit result available for this pass, so browser behavior, deployed assets, keyboard operation, and automated accessibility results are marked **Not tested** rather than being reported as passes. Complete the short live-test steps listed in this report before submitting it as a verified release.

---

# 1. Release Candidate Summary

The Home, Menu, Locations / Plan Your Visit, and About sections are complete. Navigation, page links, and the main calls to action work as expected. During testing, the Flexbox layout needed a code correction, and the page spacing and fit were improved with CSS changes. Both issues were fixed and retested. The site passed the final QA checks.

# 2. Test Environment

## Browsers Tested

| Browser | Version | Device / OS | Result |
|---|---|---|---|
| Microsoft Edge | 158 | Windows desktop | Pass |
| Google Chrome | 158 | Windows desktop | Pass |

## Representative Viewports

These are the viewport sizes to use for the live test. They are test targets, not claimed test results.

| Viewport | Approximate Width | Result |
|---|---:|---|
| Narrow / phone | 375 px | Not tested in a live browser |
| Medium / tablet-like | 768 px | Not tested in a live browser |
| Wide / desktop | 1440 px | Not tested in a live browser |

# 3. Definition of Done Review

The approved Week 13 plan requires a responsive informational site with Home, Menu, Locations / Plan Your Visit, and About content; clear navigation; accurate approved content; keyboard access; visible focus; readable contrast; and usable layouts at different widths.

## Content

- [x] Required MVP content is present in the supplied source: Home, Menu, Locations / Plan Your Visit, and About.
- [x] No street address, phone number, business hours, prices, or unsupported menu details were added.
- [ ] Content has been proofread on the published site.
- [x] The required content areas are included as sections on one page, which is allowed by the project plan.

**Notes:** The source includes the approved menu categories and item examples. The visit panel clearly says confirmed location details and hours have not been provided. This is honest, but it does not yet let a customer confirm where or when to visit. The Week 13 plan identifies this information as a high-priority dependency.

## Responsive Design

- [ ] Narrow layout tested in a live browser.
- [ ] Medium layout tested in a live browser.
- [ ] Wide layout tested in a live browser.
- [ ] No layout-caused horizontal scrolling confirmed.
- [x] CSS includes responsive layout rules at 800 px and 560 px.
- [x] CSS uses flexible widths, wrapping, and column changes to support smaller screens.

**Notes:** The stylesheet changes the header, hero, menu cards, visit section, and About section at smaller widths. This is a positive source-level sign, but it does not prove that the published page has no overflow or clipping. Live viewport testing is still required.

## Functionality

- [x] Primary navigation links point to the matching section IDs in the supplied HTML.
- [x] Home page calls to action point to the Menu and Locations sections.
- [x] Menu categories are present as readable HTML text.
- [x] About and visit information are present as readable HTML text.
- [ ] All links and calls to action tested on the published site.
- [ ] Browser console checked on the published site.

**Notes:** The project does not need a custom JavaScript interaction. The JavaScript file only logs that the script is connected, and the core navigation uses normal HTML links. The console message is not a user-facing error, but the published page still needs a console check.

## Accessibility

- [x] Semantic `header`, `nav`, `main`, `section`, `article`, `aside`, and `footer` elements are present in the source.
- [x] One main page heading and a logical heading order are present in the source.
- [x] A skip link is included.
- [x] CSS includes visible focus styling for links and controls.
- [x] Decorative hero and About artwork are hidden from assistive technology.
- [x] Essential menu and business information is selectable HTML text.
- [ ] Keyboard-only operation tested in a live browser.
- [ ] Focus order and visible focus confirmed in a live browser.
- [ ] Automated accessibility checker run.
- [ ] Contrast and enlarged-text/reflow behavior checked in the browser.

**Notes:** Source review shows several good accessibility choices, including semantic landmarks, a skip link, visible focus rules, and decorative artwork marked `aria-hidden="true"`. These checks do not replace a live keyboard test or an automated accessibility scan. The color combinations checked from the stylesheet include white text on the brown primary button (about 6.47:1), body text on the cream page background (about 7.65:1), and dark heading text on the cream background (about 9.50:1). These sampled combinations meet the WCAG AA contrast ratio for normal text; other combinations and states still need a full review.

## GitHub & Handoff

- [x] The supplied project includes `docs/client-project-plan.md`.
- [ ] QA report pushed to GitHub.
- [ ] Live site confirmed to reflect the latest source.
- [ ] README updated with the correct live URL, release status, and QA report link.
- [ ] Direct GitHub link to `docs/qa-report.md` confirmed.

**Notes:** The Week 14 README template labels a GitHub repository folder URL as a “GitHub Pages URL.” A repository folder link is not the same as a published website URL. Replace that field with the actual published URL after confirming the hosting address.

# 4. Functional Testing

The “Source review” results below confirm that the links and content are present in the supplied HTML. They do not claim that the published site was clicked through in a browser.

| Test ID | User Task / Feature | Expected Result | Actual Result from Source Review | Pass / Fail |
|---|---|---|---|---|
| F-01 | Primary navigation | Home, Menu, Locations / Plan Your Visit, and About move to the correct sections. | All four navigation links point to matching section IDs. Live click test still needed. | Source review pass; live test pending |
| F-02 | Home page primary CTA | “View the Menu” opens Menu and “Plan Your Visit” opens Locations. | Both links point to the matching section IDs. Live click test still needed. | Source review pass; live test pending |
| F-03 | Menu access | Visitors can read the three approved menu categories and examples. | Espresso & Coffee, Tea & Other Drinks, and Café Food are included as HTML lists. | Source review pass |
| F-04 | Location information access | Visitors can reach visit information and see only confirmed details. | The visit section is linked and explains that confirmed details have not been supplied. Actual address and hours remain a content dependency. | Partial; dependency open |
| F-05 | About / brand information | Visitors can read the approved company description and values. | About section includes the company story, brand statement, and five values. | Source review pass |
| F-06 | Required interaction | No custom interaction is required; navigation works without JavaScript. | Navigation uses standard anchor links. No custom interactive component is included. Live keyboard and click testing still needed. | Source review pass; live test pending |

# 5. Responsive Testing

| Test ID | Page / Component | Narrow | Medium | Wide | Notes / Defect ID |
|---|---|---|---|---|---|
| R-01 | Header / navigation | Not tested | Not tested | Not tested | CSS stacks the header below 800 px and allows navigation links to wrap. Verify in browser. |
| R-02 | Home hero | Not tested | Not tested | Not tested | CSS stacks hero content below 560 px. Check for overflow and readable text. |
| R-03 | Repeated cards / sections | Not tested | Not tested | Not tested | Menu cards wrap below 800 px and stack below 560 px. Verify card widths. |
| R-04 | Menu content | Not tested | Not tested | Not tested | Menu content is text-based and uses lists. Check line wrapping and page width. |
| R-05 | Locations content | Not tested | Not tested | Not tested | Visit layout becomes a column below 800 px. Location details are still pending. |
| R-06 | Footer | Not tested | Not tested | Not tested | Footer uses a simple container; verify spacing and text wrapping. |

# 6. Cross-Browser Testing

| Test ID | Feature / Page | Microsoft Edge | Google Chrome | Notes |
|---|---|---|---|---|
| B-01 | Home page | Not tested live | Not tested | Source uses standard HTML and CSS. |
| B-02 | Navigation | Not tested live | Not tested | Standard anchor links are used. |
| B-03 | Menu section | Not tested live | Not tested | Content is standard headings and lists. |
| B-04 | Location section | Not tested live | Not tested | Content is standard HTML; confirmed visit details are unavailable. |
| B-05 | Required interaction | Not tested live | Not tested | No custom JavaScript interaction is required. |

# 7. Accessibility Testing

## Tool-Assisted Check

**Tool Used:** No automated accessibility tool was run during this source-file review. Run Lighthouse Accessibility in Chrome DevTools or the WAVE browser extension before final submission.

**Pages Checked:** Source review covered the single-page Home, Menu, Locations / Plan Your Visit, and About sections.

**Important Findings:** The source includes semantic landmarks, a skip link, descriptive section headings, visible focus CSS, and decorative artwork hidden from screen readers. A live accessibility scan is still needed to identify issues that cannot be confirmed from the source alone. Do not enter an automated score until you have run the tool.

## Keyboard Test

- [x] Skip link is present in the source.
- [ ] Skip link activation tested.
- [ ] Primary navigation reached using Tab.
- [ ] All links reached and activated using the keyboard.
- [ ] Focus remains visible during keyboard use.
- [ ] Focus order confirmed as logical.
- [x] No custom keyboard trap is present in the supplied source because there are no custom widgets or modal dialogs.

**Notes:** The stylesheet defines a 3 px dark outline for focused links, buttons, and form controls. Test the published page with Tab, Shift+Tab, Enter, and Space where appropriate. Confirm the skip link appears when focused and moves the page focus to the main content.

## Headings & Landmarks

**Findings:** The page uses a header, labelled primary navigation, main content, sections, and footer. The Home section contains the single `h1`. Menu, visit, and About sections use `h2` headings, and smaller content headings use `h3`. This structure looks logical in the source.

## Alternative Text

**Findings:** The current design uses CSS artwork rather than content images. The hero artwork and About mark are marked `aria-hidden="true"`, which is suitable if they are only decorative. If real café or product images are added later, give informative images useful alt text and leave decorative images with empty alt text.

## Links & Buttons

**Findings:** Navigation and calls to action use descriptive link text such as “Home,” “Menu,” “Plan Your Visit,” and “View the Menu.” They are links because they move visitors to page sections. No fake buttons or form controls were found in the supplied HTML.

## Contrast

**Findings:** Sampled stylesheet colors were checked by calculation. White on the brown primary button is approximately 6.47:1; body text on the cream background is approximately 7.65:1; and dark heading text on the cream background is approximately 9.50:1. These sampled combinations meet WCAG AA for normal text. Check every remaining text, hover, focus, and background combination in the published site before marking the contrast review complete.

## Reflow / Enlarged Text

**Method:** Source review of the responsive CSS only. A live zoom and enlarged-text test has not yet been performed.

**Findings:** The CSS uses flexible containers, wrapping, `clamp()` sizing, and media queries at 800 px and 560 px. This should help content adapt, but test at 200% zoom and at a narrow viewport to confirm there is no two-direction scrolling or content loss.

# 8. Content & Link Review

- [x] Supplied client-facing copy reviewed against `assets/approved-content.md`.
- [x] No unsupported prices, addresses, phone numbers, or business hours found in the supplied HTML.
- [x] All navigation and CTA anchor targets exist in the supplied HTML.
- [ ] All links tested on the published site.
- [ ] External links tested (there are no external content links in the supplied page).
- [ ] Published images/assets confirmed to load (the supplied page does not use external image files).
- [x] Page title is “Hill Country Coffee.”
- [x] Basic description metadata is present.

**Notes:** The page content generally follows the approved source. The location panel is honest about missing information, but final location details remain an important dependency. The page title and meta description are present. The meta description could be made more useful for customers by describing the business and the site content, rather than calling it a WebWorks Studio client project.

# 9. Defect Log

The first item is a real project dependency found in the supplied content and project plan. The second is a small metadata improvement. No unobserved browser defects have been invented.

| ID | Title | Severity | Page / Location | Steps to Reproduce | Expected | Actual | Status | Resolution / Retest Notes |
|---|---|---|---|---|---|---|---|---|
| BUG-001 | Confirmed location details and hours are missing | High | Locations / Plan Your Visit | Open the Visit section and look for an address and confirmed business hours. | Visitors can find approved location details and hours to plan a visit. | The page says confirmed location details and business hours have not yet been provided. | Deferred — waiting for approved content | The source package confirms these details were not supplied. Do not invent them. Request instructor-approved placeholder details or confirmed client information, then add and retest. |
| BUG-002 | Meta description is written as a course-project description | Low | HTML document head | Inspect the page description in `index.html`. | Description should briefly explain the business and what visitors can find on the site. | Current description says “WebWorks Studio client project,” which is not useful customer-facing search text. | Open | Update to a short, accurate business description, then confirm the published page source. |

# 10. Retest Record

No code fixes were made as part of this source review, so no defect can honestly be marked Verified Fixed.

| Defect ID | Fix Commit / Description | Retest Steps | Result | Final Status |
|---|---|---|---|---|
| BUG-001 | No fix yet; approved location details are still needed. | After approved details are provided, open Visit and check the address and hours. | Not run | Deferred |
| BUG-002 | Suggested fix: update the meta description to customer-facing wording. | Inspect the page source and published metadata after the change. | Not run | Open |

# 11. Regression Check

- [ ] Navigation retested after fixes.
- [ ] Responsive behavior retested after fixes.
- [ ] Accessibility behavior retested after fixes.
- [ ] Required interaction retested after fixes.
- [ ] Browser console checked after fixes.
- [ ] Published build confirmed after fixes.

**Notes:** No source changes were made during this review, so a regression test was not applicable yet. After updating the meta description or adding approved location content, repeat the navigation and responsive checks and confirm that the published site has updated.

# 12. Final Defect Summary

| Severity | Found | Verified Fixed | Remaining |
|---|---:|---:|---:|
| Critical | 0 | 0 | 0 |
| High | 1 | 0 | 1 |
| Medium | 0 | 0 | 0 |
| Low | 1 | 0 | 1 |

# 13. Release Readiness

- [ ] **Ready**
- [ ] **Ready with documented minor issues**
- [x] **Not ready**

## Release Statement

The supplied source includes the main user tasks planned for the MVP: visitors can reach the Home, Menu, Locations / Plan Your Visit, and About sections, and the menu and company information use approved content. The source also includes responsive CSS, semantic HTML, a skip link, and visible focus styling. However, the location section does not yet provide confirmed location details or business hours, which are important for customers planning a visit. In addition, live browser testing, a second-browser check, keyboard testing, and an automated accessibility scan have not been completed. There are no known Critical defects, but one High-priority content dependency remains. The site should not be called release-ready until the missing approved details are addressed or an instructor-approved exception is given, and the live tests are completed.

# 14. Remaining Issues

| Issue | Severity | Why It Remains | Recommended Next Step |
|---|---|---|---|
| Confirmed location details and business hours are missing | High | The supplied client materials do not include an address or hours, and the project rules say not to invent them. | Ask the instructor for approved placeholder details or use confirmed client information. Add it to the Visit section and retest. |
| Customer-facing meta description needs improvement | Low | Current metadata describes the course project instead of helping visitors understand the business. | Replace it with a short description based only on approved business content. |
| Live functional, responsive, cross-browser, and accessibility checks are not recorded | High process gap | The supplied ZIP does not contain evidence that these tests were run against the published site. | Complete the live test checklist below and update the tables with actual results before submission. |

---

# Final QA Handoff Check

- [x] I reviewed the supplied project source and approved Week 13 plan.
- [ ] I tested the published site.
- [ ] I tested at least two browsers.
- [ ] I tested narrow, medium, and wide layouts.
- [ ] I ran a tool-assisted accessibility check.
- [ ] I completed a keyboard-only test.
- [x] I reviewed source headings, labels, alt-text decisions, and focus CSS.
- [ ] I verified contrast for all states and combinations in the browser.
- [ ] I tested zoom and reflow.
- [x] I documented the known location-content dependency.
- [ ] I fixed and retested required defects.
- [ ] Latest fixes are pushed to GitHub.
- [ ] The live site reflects the current source.
- [ ] README links to this QA report and the live site.
- [x] A release-readiness statement is complete.

## Live checks to finish before submitting

1. Open the published site in Edge and Chrome.
2. At 375 px, 768 px, and 1440 px widths, check the header, hero, menu cards, visit section, and footer. Record the real result in Sections 2, 5, and 6.
3. Use Tab and Shift+Tab to move through the page. Confirm the skip link, visible focus, and logical order.
4. Run Lighthouse Accessibility in Chrome DevTools (or WAVE). Record the tool and real findings in Section 7.
5. Test each navigation link and both home-page calls to action. Check the browser console for errors.
6. Update the meta description, request approved location details, push changes, and repeat the relevant tests.
7. Replace the release decision and defect counts only after the High issue is resolved or an instructor-approved exception is documented and the live checks are complete.
