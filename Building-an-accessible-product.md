# Building an accessible product
## Introduction 

All government websites are required by Section 508 of the Rehabilitation Act to be accessible to people with disabilities. This document discusses how we can meet WCAG 2.0 AA standards. 

This document is intended to be a minimal overview of approach to accessibility that links to (but doesn't replicate) existing resources, documentation, and learning. 

## WCAG 2.0 AA standard

The Web Content Accessibility Guidelines (WCAG, pronounced Wuh-kag) from the W3C outline the minimum standard websites should follow in order to ensure baseline accessibility. Conforming to these standards does not ensure that your website is fully accessible, or that it's easily used by people with disabilities. However, it creates a concrete framework for ensuring compliance. 

## Accessibility defects severity scale 

Severity | Description
--- | :--- 
Critical | This issue results in severe barriers for users with disabilities, either because content is blocked or functionality is inoperable. It causes global issues across the project because people with disabilities are unable to use it. This violation must be resolved before content/functionality can be considered fully compliant. Remediation should be a top priority.
High | This issue results in significant barriers for individuals with disabilities. Some important content/functionality is not accessible. Users of Assistive Technology may not be able to access all content and/or functionality. Remediation should be a priority.
Medium | This issue results in some barriers for individuals with disabilities but will not prevent them from accessing fundamental elements or content. This violation must be resolved before content/functionality can be considered fully compliant.
Low | This issue causes minimal impact for users with disabilities. This may be a technical violation of the law but doesn’t make the content inaccessible. This content/functionality should be remediated in order to be considered fully compliant, but remediation can be given a low priority.

## Automated and manual testing

Automated accessibility testing can catch up to 40 percent of problems on websites. See resources below:
- [Axe rule descriptions](https://github.com/dequelabs/axe-core/blob/develop/doc/rule-descriptions.md)
- [Jest axe documentation](https://github.com/nickcolley/jest-axe)

In order to catch most errors, team members need to perform two quick manual tests –

1. Keyboard testing
2. Screen reader testing

## Manual Testing with Screenreaders
JAWS is used to conduct 508 compliance audits and is only available on Windows. VoiceOver is the default screenreader for MacOS. Below are links to guides detailing the keyboard commands for each:
- [Voiceover](https://dequeuniversity.com/screenreaders/voiceover-keyboard-shortcuts)([PDF version](https://dequeuniversity.com/assets/pdf/screenreaders/voiceover-osx-guide.pdf))
- [JAWS](https://dequeuniversity.com/screenreaders/jaws-keyboard-shortcuts)([PDF version](https://dequeuniversity.com/assets/pdf/screenreaders/jaws-guide.pdf))
## Resources and support
- [WCAG 2.0 AA documentation](https://www.w3.org/WAI/WCAG21/quickref/?versions=2.0&currentsidebar=%23col_customize&levels=aaa)
- [WebAIM](https://webaim.org/)


## Learning

### Inclusive design
- [Microsoft inclusive design](https://www.microsoft.com/design/inclusive/)

### General accessibility

- [Udacity training course](https://www.udacity.com/course/web-accessibility--ud891)
- [A11y Weekly email newsletter](https://a11yweekly.com/)
- [DeQue University](https://dequeuniversity.com/)

### React accessibility
- [React a11y docs](https://reactjs.org/docs/accessibility.html)
- [Mozilla React a11y](https://developer.mozilla.org/en-US/docs/Learn/Tools_and_testing/Client-side_JavaScript_frameworks/React_accessibility)

### JAWS

- [Freedom Scientific's Surf's Up JAWS training](https://www.freedomscientific.com/SurfsUp/_Surfs_Up_Start_H)

### Additional a11y Resources
- [Digital a11y cheatsheets](https://www.digitala11y.com/accessibility-cheat-sheets/)
- [Accessibility Developer Guide](https://www.accessibility-developer-guide.com/) - gives examples of bad practices
- [W3C resources](https://www.w3.org/WAI/roles/) ([link to ARIA practices](https://www.w3.org/TR/wai-aria-practices/))
- [A11y Project resources](https://www.a11yproject.com/resources/)
- [Google a11y guide](https://developers.google.com/web/fundamentals/accessibility)
- [Mozilla a11y page](https://developer.mozilla.org/en-US/docs/Web/Accessibility)