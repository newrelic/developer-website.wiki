# Emergency Runbook -- developer.newrelic.com

This site is hosted on [AWS Amplify](https://aws.amazon.com/amplify/) and is maintained and supported by New Relic's Developer Experience team. If you have any questions or comments, please reach out to [devexperience@newrelic.com](mailto:devexperience@newrelic.com).

## Alerts

[Alerts](https://staging-one.newrelic.com/launcher/nrai.launcher?launcher=eyJhY2NvdW50SWQiOjEwMTc1MTA2fQ==&pane=eyJuZXJkbGV0SWQiOiJhbGVydGluZy11aS1jbGFzc2ljLnBvbGljaWVzIiwibmF2IjoiUG9saWNpZXMiLCJwb2xpY3lJZCI6IjYwMDA5In0=&sidebars[0]=eyJuZXJkbGV0SWQiOiJucmFpLm5hdmlnYXRpb24tYmFyIiwibmF2IjoiUG9saWNpZXMifQ==)

## Dashboards

[Troubleshooting dashboard](https://staging-one.newrelic.com/launcher/dashboards.launcher?launcher=eyJ0aW1lUmFuZ2UiOnsiYmVnaW5fdGltZSI6bnVsbCwiZW5kX3RpbWUiOm51bGwsImR1cmF0aW9uIjpudWxsfSwiJGlzRmFsbGJhY2tUaW1lUmFuZ2UiOnRydWV9&pane=eyJuZXJkbGV0SWQiOiJkYXNoYm9hcmRzLmRhc2hib2FyZCIsImVudGl0eUlkIjoiTVRBeE56VXhNRFo4VmtsYWZFUkJVMGhDVDBGU1JId3hNemt5T1RJIiwiZmVhdHVyZUZsYWdzIjp7Ik5SMS9kYXNoYm9hcmRzX19hZGRfd2lkZ2V0X3NsaWRlb3V0X2VuYWJsZWQiOnRydWUsIk5SMS9kYXNoYm9hcmRzX19kYXNoY293X2N1ZCI6dHJ1ZSwiTlIxL2Rhc2hib2FyZHNfX2Rhc2hjb3dfcmVhZCI6dHJ1ZSwiTlIxL2Rhc2hib2FyZHNfX21xX2pzb25fZWRpdG9yIjpmYWxzZSwiTlIxL2Rhc2hib2FyZHNfX3BhZ2luYXRlZF9kYXNoYm9hcmRzX2N1ZCI6dHJ1ZSwiTlIxL3dhbmRhX2luc2lnaHRzX19tdWx0aV9xdWVyeSI6dHJ1ZX0sImlzVGVtcGxhdGVFbXB0eSI6ZmFsc2UsImVkaXRNb2RlIjpmYWxzZSwiaXNTYXZpbmdFZGl0Q2hhbmdlcyI6ZmFsc2V9)

## Rollback a release

Use the Amplify Console UI to select a previous build and redeploy that build.

Steps to redeploy in Amplify:

1. Log into the Amplify Console via nr-prod okta.
2. Select the `developer-website` app. Under `Frontend environments`, select `master`.
3. Click the `View build history` button to see all the previous builds that have run.
4. Find the appropriate build to roll back to. Click `Build #xxx` to select that build.
5. Click `Redeploy this version`. Validate once the deploy is finished.
6. Notify The Developer Experience Team and the @hero in #help-dex-experience of the rollback so we can address the underlying issue.

## Environments

This project supports three environments, local development, staging (a.k.a. development), and production.

### Production

Corresponds to the [`master`](https://github.com/newrelic/developer-website/tree/master) branch

New Relic Domains: [https://developer.newrelic.com](https://developer.newrelic.com)

[New Relic Browser monitoring](https://staging-one.newrelic.com/launcher/nr1-core.explorer?launcher=eyJhY2NvdW50SWQiOjEsInRpbWVSYW5nZSI6eyJiZWdpbl90aW1lIjpudWxsLCJlbmRfdGltZSI6bnVsbCwiZHVyYXRpb24iOjE4MDAwMDB9LCIkaXNGYWxsYmFja1RpbWVSYW5nZSI6dHJ1ZX0=&pane=eyJuZXJkbGV0SWQiOiJicm93c2VyLWVudGl0eS1wcmV2aWV3LmJyb3dzZXItYXBwbGljYXRpb24tcHJldmlldyIsImlzT3ZlcnZpZXciOnRydWUsImVudGl0eUlkIjoiTVRBeE56VXhNRFo4UWxKUFYxTkZVbnhCVUZCTVNVTkJWRWxQVG53eU1qSTNNelE1T0EifQ==&sidebars[0]=eyJuZXJkbGV0SWQiOiJucjEtY29yZS5hY3Rpb25zIiwiZW50aXR5SWQiOiJNVEF4TnpVeE1EWjhRbEpQVjFORlVueEJVRkJNU1VOQlZFbFBUbnd5TWpJM016UTVPQSIsInNlbGVjdGVkTmVyZGxldCI6eyJuZXJkbGV0SWQiOiJicm93c2VyLWVudGl0eS1wcmV2aWV3LmJyb3dzZXItYXBwbGljYXRpb24tcHJldmlldyIsImlzT3ZlcnZpZXciOnRydWV9fQ==)
 
### Staging (Development)

Amplify Domain: [https://master.dlyi50rq9kt6c.amplifyapp.com/](https://master.dlyi50rq9kt6c.amplifyapp.com/)

[New Relic Browser monitoring](https://staging-one.newrelic.com/launcher/nr1-core.explorer?launcher=eyJhY2NvdW50SWQiOjEsInRpbWVSYW5nZSI6eyJiZWdpbl90aW1lIjpudWxsLCJlbmRfdGltZSI6bnVsbCwiZHVyYXRpb24iOjE4MDAwMDB9LCIkaXNGYWxsYmFja1RpbWVSYW5nZSI6dHJ1ZX0=&pane=eyJuZXJkbGV0SWQiOiJicm93c2VyLWVudGl0eS1wcmV2aWV3LmJyb3dzZXItYXBwbGljYXRpb24tcHJldmlldyIsImVudGl0eUlkIjoiTVRBeE56VXhNRFo4UWxKUFYxTkZVbnhCVUZCTVNVTkJWRWxQVG53eU1qSTNNelV6TVEifQ==&sidebars[0]=eyJuZXJkbGV0SWQiOiJucjEtY29yZS5hY3Rpb25zIiwiZW50aXR5SWQiOiJNVEF4TnpVeE1EWjhRbEpQVjFORlVueEJVRkJNU1VOQlZFbFBUbnd5TWpJM016VXpNUSIsInNlbGVjdGVkTmVyZGxldCI6eyJuZXJkbGV0SWQiOiJicm93c2VyLWVudGl0eS1wcmV2aWV3LmJyb3dzZXItYXBwbGljYXRpb24tcHJldmlldyJ9fQ==)

### Local Development

To run, execute `npm start` from the root of this repository.

Should you want New Relic Browser instrumentation while developing locally, you will need to add an additional configuration option to `gatsby-config.js` for the `gatsby-plugin-newrelic` plugin.

## Architecture

The site is built using the following technology:

* [GatsbyJS](https://www.gatsbyjs.org/) + [React](https://reactjs.org/)
* [MDX](https://mdxjs.com/)
* [SCSS](https://sass-lang.com/)
* [Amplify](https://aws.amazon.com/amplify)

In addition, the site uses the following tracking tools:

* [New Relic Browser Agent](https://docs.newrelic.com/docs/browser/new-relic-browser/getting-started/introduction-new-relic-browser)
* [Google Tag Manager](https://tagmanager.google.com/)
* [Google Search Console](https://search.google.com/search-console/about)

## Common Issues

No issues yet!

## Help/Support Channels

* [@hero in #help-dev-experience](https://newrelic.slack.com/archives/CPE597DNY)




