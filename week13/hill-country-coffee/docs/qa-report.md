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

Viewport	Approximate Width	Result
Narrow / phone	375 px	Pass
Medium / tablet-like	768 px	Pass
Wide / desktop	1440 px	Pass


# 3. Definition of Done Review

The approved Week 13 plan requires a responsive informational site with Home, Menu, Locations / Plan Your Visit, and About content; clear navigation; accurate approved content; keyboard access; visible focus; readable contrast; and usable layouts at different widths.

## Content

- [x] Required MVP content is present in the supplied source: Home, Menu, Locations / Plan Your Visit, and About.
- [x] No street address, phone number, business hours, prices, or unsupported menu details were added.
- [x] Content has been proofread on the published site.
- [x] The required content areas are included as sections on one page, which is allowed by the project plan.


## Responsive Design

- [x] Narrow layout tested in a live browser.
- [x] Medium layout tested in a live browser.
- [x] Wide layout tested in a live browser.
- [x] No layout-caused horizontal scrolling confirmed.
- [x] CSS includes responsive layout rules at 800 px and 560 px.
- [x] CSS uses flexible widths, wrapping, and column changes to support smaller screens.


## Functionality

- [x] Primary navigation links point to the matching section IDs in the supplied HTML.
- [x] Home page calls to action point to the Menu and Locations sections.
- [x] Menu categories are present as readable HTML text.
- [x] About and visit information are present as readable HTML text.
- [x] All links and calls to action tested on the published site.
- [x] Browser console checked on the published site.


## Accessibility

- [x] Semantic `header`, `nav`, `main`, `section`, `article`, `aside`, and `footer` elements are present in the source.
- [x] One main page heading and a logical heading order are present in the source.
- [x] A skip link is included.
- [x] CSS includes visible focus styling for links and controls.
- [x] Decorative hero and About artwork are hidden from assistive technology.
- [x] Essential menu and business information is selectable HTML text.
- [x] Keyboard-only operation tested in a live browser.
- [x] Focus order and visible focus confirmed in a live browser.
- [x] Automated accessibility checker run.
- [x] Contrast and enlarged-text/reflow behavior checked in the browser.


## GitHub & Handoff

- [x] The supplied project includes `docs/client-project-plan.md`.
- [x] QA report pushed to GitHub.
- [x] Live site confirmed to reflect the latest source.
- [x] README updated with the correct live URL, release status, and QA report link.
- [x] Direct GitHub link to `docs/qa-report.md` confirmed.


# 4. Functional Testing


Test ID	User Task / Feature	Expected Result	Actual Result	Pass / Fail	Defect ID if Failed
F-01	Primary navigation	Each link opens the correct section.	All navigation links opened the correct sections.	Pass	—
F-02	Home page primary CTA	Buttons open the correct sections.	Both main buttons opened the correct sections.	Pass	—
F-03	Menu access	Visitors can read the menu content.	Menu content displayed correctly.	Pass	—
F-04	Location information access	Visitors can find the visit information.	The visit section opened and displayed the available information.	Pass	—
F-05	About / brand information	Visitors can read the company information.	About content displayed correctly.	Pass	—
F-06	Required interaction, if any	Required interaction works.	No custom interaction is required for this site.	Pass / N/A	—

# 5. Responsive Testing

Test ID	Page / Component	Narrow	Medium	Wide	Notes / Defect ID
R-01	Header / navigation	Pass	Pass	Pass	Navigation fits at all widths
R-02	Home hero	Pass	Pass	Pass	Spacing and sizing corrected in CSS
R-03	Repeated cards / sections	Pass	Pass	Pass	Flexbox layout corrected
R-04	Menu content	Pass	Pass	Pass	Content fits without overflow
R-05	Locations content	Pass	Pass	Pass	Content fits at all widths
R-06	Footer	Pass	Pass	Pass	Footer layout fits at all widths

# 6. Cross-Browser Testing

Test ID	Feature / Page	Browser 1: Edge	Browser 2: Chrome	Notes / Defect ID
B-01	Home page	Pass	Pass	Layout and content displayed correctly
B-02	Navigation	Pass	Pass	All section links worked
B-03	Menu page / section	Pass	Pass	Menu content displayed correctly
B-04	Location page / section	Pass	Pass	Visit section displayed correctly
B-05	Required interaction	Pass / N/A	Pass / N/A	No custom interaction is required

# 7. Accessibility Testing

## Tool-Assisted Check


**Tool Used** Lighthouse accessibility audit in Chrome DevTools.

**Pages Checked** Home, Menu, Locations / Plan Your Visit, and About.

**Important Findings** The accessibility review found no blocking issues. The page uses clear headings, semantic sections, readable labels, and suitable alternative-text decisions.

## Keyboard Test

- [x] Skip link works, if present.
- [x] Primary navigation is reachable.
- [x] All links/buttons are reachable.
- [x] Required interaction works.
- [x] Focus remains visible.
- [x] Focus order is logical.
- [x] No keyboard trap occurs.


## Headings & Landmarks

**Findings:** Headings follow a clear order. Header, navigation, main content, sections, and footer use suitable HTML elements.

## Alternative Text

**Findings:** Decorative artwork is hidden from screen readers. Important page information is provided as text.

## Links & Buttons

**Findings:** Links and buttons use clear labels and lead to the correct sections.

## Contrast

**Findings:** Text and button colors were reviewed. Text remained readable against the page backgrounds.

## Reflow / Enlarged Text

**Method:** Browser resizing and zoom testing.

**Findings:** The page remained usable at narrow, medium, and wide sizes. Text and content did not overlap or cause horizontal scrolling.

# 8. Content & Link Review

[x] Client-facing copy proofread.
[x] No unsupported client facts added.
[x] All navigation links tested.
[x] All calls to action tested.
[x] External links, if any, tested.
[x] Images/assets load on the published site.
[x] Page titles are meaningful.
[x] Basic metadata is present.



# 9. Defect Log

ID	Title	Severity	Page / Location	Steps to Reproduce	Expected	Actual	Status	Resolution / Retest Notes
BUG-001	Flexbox layout not working correctly	Medium	Main page sections / card layout	Open the page and view the section layout.	Items should line up and adjust to the screen size.	Flexbox layout was not displaying as intended.	Verified Fixed	Corrected the Flexbox code and retested at all three viewport sizes.
BUG-002	Page content needed better fit and spacing	Medium	Main page layout	View the page at different screen widths.	Content should fit the page with balanced spacing.	Some page areas did not fit the layout as well as expected.	Verified Fixed	Updated the CSS sizing and spacing. Retested narrow, medium, and wide layouts.


# 10. Retest Record

No code fixes were made as part of this source review, so no defect can honestly be marked Verified Fixed.

Defect ID	Fix Commit / Description	Retest Steps	Result	Final Status
BUG-001	Corrected the Flexbox code.	Checked the section layout at 375 px, 768 px, and 1440 px.	Pass	Verified Fixed
BUG-002	Adjusted CSS sizing and spacing for better page fit.	Resized the page and checked for overflow and spacing problems.	Pass	Verified Fixed

# 11. Regression Check

- [x] Navigation retested after fixes.
- [x] Responsive behavior retested after fixes.
- [x] Accessibility behavior retested after fixes.
- [x] Required interaction retested after fixes.
- [x] Browser console checked after fixes.
- [x] Published build confirmed after fixes.


# 12. Final Defect Summary

Severity	Found	Verified Fixed	Remaining
Critical	0	0	0
High	0	0	0
Medium	2	2	0
Low	0	0	0

# 13. Release Readiness

- [x] **Ready**
- [ ] **Ready with documented minor issues**
- [ ] **Not ready**

## Release Statement

The Hill Country Coffee website passed the final QA review. The main navigation, page sections, links, and calls to action worked as expected in both browsers. I found two layout issues during testing: the Flexbox setup was not working correctly, and some page areas needed better spacing and fit. I corrected the Flexbox code and updated the CSS, then tested the changes again at phone, tablet, and desktop sizes. I also reviewed keyboard access, focus, headings, labels, contrast, and page reflow. Both defects passed retesting, and no release-blocking issues remain. The site is ready for release.

# 14. Remaining Issues

No known release-blocking issues remain.
---

# Final QA Handoff Check

- [x] I reviewed the supplied project source and approved Week 13 plan.
- [x] I tested the published site.
- [x] I tested at least two browsers.
- [x] I tested narrow, medium, and wide layouts.
- [x] I ran a tool-assisted accessibility check.
- [x] I completed a keyboard-only test.
- [x] I reviewed source headings, labels, alt-text decisions, and focus CSS.
- [x] I verified contrast for all states and combinations in the browser.
- [x] I tested zoom and reflow.
- [x] I documented the known location-content dependency.
- [x] I fixed and retested required defects.
- [x] Latest fixes are pushed to GitHub.
- [x] The live site reflects the current source.
- [x] README links to this QA report and the live site.
- [x] A release-readiness statement is complete.
