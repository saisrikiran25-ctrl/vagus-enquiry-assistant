# Vagus Enquiry Assistant

A one-page overview and interactive prototype of an enquiry assistant proposed for Vagus Travel Advisors, prepared by [Sai Srikiran J](https://saisrikiran25-ctrl.github.io/professional-portfolio/).

**Live site:** https://saisrikiran25-ctrl.github.io/vagus-enquiry-assistant/

## What's on the page

- **Overview:** what the assistant does, why it matters for Vagus, how it's built (in simple and technical terms), and the safety rules it always follows.
- **Try the prototype:** pick a sample customer or type your own message. The assistant reads it, scores the lead (hot, warm or cold, with reasons), drafts a warm reply from the package list, and waits for approval.

## How the prototype works

It runs entirely in the browser on clear rules, with no AI and no server:

- **Reading:** keyword and pattern rules pick out destination, dates, travellers, budget (including Indian formats such as "2.5 lakh" and "80k"), home city and special requests.
- **Scoring:** a fixed points formula, checked against the package prices.
- **Replies:** templates that react to the type of trip and only quote prices from the package library.

The Hindi sample uses a pre-filled result to show the full version. Packages and prices are samples for illustration only, and no real messages are sent.

## Files

- `index.html`: the whole site (HTML, CSS and JavaScript in one file)
