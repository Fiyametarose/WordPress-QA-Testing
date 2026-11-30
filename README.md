# WordPress QA Testing

An April 2025 SWE3050 collaborative software-testing case study documented in
the accompanying sanitized report. This is a report-based academic case study,
not a runnable WordPress test suite.

## What the report describes

The report documents a locally hosted WordPress test environment and a
13-case test plan covering:

- Selenium WebDriver automation written in Python for login, post creation,
  plugin installation, and theme activation.
- PHPUnit/PHP tests for login behavior, posts, comments, and database
  connectivity.
- A Docker-based WordPress environment backed by MySQL.
- WPScan security assessment, manual responsive checks, and cross-browser
  checks in Chrome, Firefox, and Edge.
- Testing strategies described as ISTQB-based, including risk-focused,
  regression-averse, methodical, and reactive approaches.

The report says nine tests were automated and four were manual. These are
descriptions of the coursework report; they are not independently reproduced
results.

## Report and privacy

[`wordpress-qa-testing-report-sanitized.pdf`](wordpress-qa-testing-report-sanitized.pdf)
is a public-use preparation copy. Its cover-page collaborator identities and
student registration numbers, test-account credentials, and temporary
browser/container identifiers have been redacted. One screenshot containing
account details and an unverified security claim was replaced with a redaction
notice. The original report remains private and unchanged.

Collaborator names are omitted for privacy. The PDF begins with a publication
note explaining the report's limitations and includes an additional warning
on the page containing its security assertions.

## Result inconsistencies and limitations

The report's own results conflict:

- Its summary gives 11 passed, one passed with warnings, and one failed, while
  the conclusion says all 13 tests succeeded.
- Plugin installation is marked failed in a table although a screenshot says
  it succeeded.
- Media-upload and WPScan statuses conflict with their accompanying remarks.
- The role-escalation assertion is described as a critical vulnerability even
  though the report says the manual UI blocked the action.

The role-escalation statement and WPScan observations are historical,
unverified claims, not confirmed vulnerabilities. The supplied files did not
include the referenced Selenium/PHPUnit source scripts, Docker configuration,
or a runnable WordPress environment. No scripts have been reconstructed or
executed, and no security finding is claimed here.

## Reproduction status

There is no executable setup or test command in this repository preparation
because the original test implementation and environment were not available.
This project should be presented as a documented case study unless the
original scripts and a reproducible environment are recovered.
