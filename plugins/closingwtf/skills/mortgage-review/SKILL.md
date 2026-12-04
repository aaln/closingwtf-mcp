---
name: mortgage-review
description: Analyze a US mortgage document with closing.wtf (free) and explain it in plain language. Use when the person shares or mentions a Loan Estimate, Closing Disclosure or monthly mortgage statement PDF, or asks about their mortgage or home costs - closing costs, lender fees, whether an offer is good, comparing loan offers, points, refinancing, paying extra, escrow, or mortgage insurance.
---

# Review a mortgage document with closing.wtf

closing.wtf is a free tool that reads a mortgage document and explains it, to help people make better decisions
about their mortgage and their home. No account or payment is needed. This plugin connects to it through the
`closingwtf` MCP server. Its tools are named below by their short names.

It reads three kinds of PDF:

- **Loan Estimate**: the three-page offer a lender sends within three business days of an application.
- **Closing Disclosure**: the five-page final version, sent at least three business days before closing.
- **Monthly mortgage statement**: for a loan the person already has.

Other mortgage documents get a partial report at best. If the person has something else (an escrow analysis, a
payoff quote, a 1098), say so before uploading.

## If the person has a document

1. **Find the PDF** and confirm with the person which file it is. Do not open or print its contents into the
   conversation; the report is the readable version.

2. **Ask before uploading.** Say, in one or two sentences: the file will be uploaded to closing.wtf, which stores
   and analyzes it; the report can be opened by anyone who has its link; using it means accepting closing.wtf's
   [Terms of Service](https://closingwtf.com/legal/terms-of-service.pdf) and
   [Privacy Policy](https://closingwtf.com/legal/privacy-policy.pdf). Continue only when they say yes.

3. **Get the file's SHA-256 and size.**

   ```bash
   shasum -a 256 "FILE" 2>/dev/null || sha256sum "FILE"
   wc -c < "FILE"
   ```

4. **Call `prepare_upload`** with `sha256` and `size_bytes`. Run the `curl` command it returns, with `FILE`
   replaced by the path. If it says the file is already uploaded, skip the command.

5. **Call `analyze_document`** with the same `sha256` and `user_agreed_to_terms: true`. It waits for the result.
   If the answer says `status: processing`, call `get_analysis` with the `report_id` until it says
   `status: complete`. Most documents take 20 to 90 seconds.

6. **Explain the report to the person.** Do not paste the whole report.
   - Start with the "In short" paragraph in your own words, then the steps under "What to do next".
   - Name anything the checks mark as needing action, with the dollar amount.
   - Give them the report link. The page shows the report next to their document and has a PDF download.
   - Use the report's figures as given. Do not recompute them, and do not add claims about current market
     rates; closing.wtf does not provide them and neither should you unless the person gives you a real quote.
   - Say once that this is general guidance from their document, not legal or financial advice, and that their
     lender or servicer can confirm the details.

Useful follow-ups to offer: drafting the message to the lender that asks for the changes the report suggests,
comparing this offer with another one, or running the numbers with a calculator below.

## Comparing offers

Analyze each Loan Estimate, then call `get_analysis` with `format: "json"` for each. Compare the same lines on
every offer: interest rate, APR, points, lender fees (section A), total closing costs, cash to close, and monthly
principal and interest. Check that the loan amount, term and loan type match before comparing prices. Use
`compare_rate_offers` to turn a lower rate with higher upfront cost into a break-even in months.

## Questions that need no document

These calculators work on numbers the person gives you:

- `mortgage_payment`: monthly principal and interest, and total interest.
- `compare_rate_offers`: two rates on the same loan, with the break-even on points or fees.
- `extra_payment`: what paying extra each month does to the payoff date and interest.
- `refinance_break_even`: keeping a loan versus a refinance the person has been quoted.

To see what a report looks like without uploading anything, call `get_analysis` with `report_id: "sample"`.

## Keep the person's documents private

- The report link works for anyone who has it. Give it to the person only. Do not put it in commit messages,
  pull requests, issues, logs or any file in a repository.
- Do not copy the PDF or the report into a repository or commit them. If you save anything, save it outside
  version control and say where.
- Reports are removed after 60 days.
