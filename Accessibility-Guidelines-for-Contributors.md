## Accessibility Goals
Mirador aims to comply with the [Web Content Accessibility Guidelines (WCAG) 2.1 AA](https://www.w3.org/WAI/standards-guidelines/wcag/). These guidelines, authored by the W3C and legally adopted in the [United States](https://www.section508.gov/sites/default/files/2017_508-Refresh-Fact-sheet-updated.pdf), [Canada](http://www.tbs-sct.gc.ca/pol/doc-eng.aspx?id=23601), and [Europe](https://www.w3.org/blog/2018/09/wcag-2-1-adoption-in-europe/), are comprehensive and provide the success criteria designers and developers need to build accessible web applications. To be clear, compliance with the AA guidelines also requires compliance with A guidelines. 

Some criteria can be [automatically tested with existing tools](https://github.com/GoogleChrome/lighthouse/blob/master/docs/readme.md#using-programmatically), and may even become a part of our testing pipeline. Other criteria will require manual review, and we recommend all contributors test their code and designs using [the WAVE Chrome extension](https://chrome.google.com/webstore/detail/wave-evaluation-tool/jbbplnpkjmmeebjpijfedlgcdilocofh?hl=en-US) before submitting PRs.

Changes will be requested for any code that does not comply with the WCAG 2.1 AA standard. A reviewer who catches an accessibility issue should provide enough feedback for the contributor to be able to fix any accessibility issues quickly and without major burden.

The Mozilla Developer Network has [some excellent resources](https://developer.mozilla.org/en-US/docs/Web/Accessibility) for better understanding Accessibility and the WCAG.
