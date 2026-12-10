# Best Referral Code

[bestreferralcode.app](https://bestreferralcode.app) is an independent directory of referral codes, invite codes and promo codes where people share their own codes. It covers crypto exchanges, cards, wallets, trading terminals and apps. Each page says what the code gives a new user, where it goes in the sign-up form and when it was last checked.

## Codes come from users

Anyone can [add a code](https://bestreferralcode.app/submit) to a service that is already listed, or suggest a service that is missing. No account is needed. A code that is accepted appears on the page of its service with the name its owner chose. An AI agent can send in a person's code as well, through the `submit_referral_code` tool of the MCP server. It lands in the same queue as the form.

## Every code is reviewed first

Nothing a user sends is published automatically. It goes to a review queue, and a person checks it before it is listed.

1. The code is tested on the service's real sign-up screen.
2. The bonus is compared with the service's official referral terms.
3. The page shows the date of the last check.
4. When an offer ends or changes, the page is updated or removed.

Duplicates, codes that do not work and links that are not the service's own referral links are turned down. The method is described on the [about page](https://bestreferralcode.app/about).

## For AI agents

| Repository | What it is |
|---|---|
| [referral-code-mcp](https://github.com/bestreferralcode-app/referral-code-mcp) | The MCP server at `https://bestreferralcode.app/mcp` and the skill for its tools. An agent finds a code, reads the sign-up steps, compares bonuses and sends in a person's own code for review. |
| [referral-code-before-signup](https://github.com/bestreferralcode-app/referral-code-before-signup) | An agent skill that looks for a tested code before it signs a person up. It needs no MCP server. |

## How the site is funded

These are referral codes. When someone signs up with one, the service may pay a reward to the person who shared the code or to the site. It costs the new user nothing and does not reduce their bonus. Best Referral Code is not affiliated with any listed service.

## Contact

Write to info@bestreferralcode.app or use the [contact page](https://bestreferralcode.app/contact) to report an expired code.
