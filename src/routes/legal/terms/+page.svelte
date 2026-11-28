<script lang="ts">
  import Seo from '#lib/Seo.svelte';
  import { legal } from '#lib/legal.ts';
  import { pricing } from '#lib/pricing.ts';

  const { entity, governingState, supportEmail } = legal;
  const { trialDays, referralShare } = pricing;
</script>

<Seo
  title="Terms of service · Common Kit"
  description="The agreement between you and Common Kit for using the apps we host."
  path="/legal/terms/"
/>

<h1>Terms of service</h1>
<p class="lede">These terms are the agreement between you and {entity} (“Common Kit”, “we”) for using the apps we host. By creating an account, you agree to them.</p>

<section class="summary" aria-labelledby="short-version">
  <h2 id="short-version">The short version</h2>
  <ul>
    <li>Your data is yours. We use it only to run the apps for you.</li>
    <li>Recommendations are advice. We never change your website, and we can’t promise results.</li>
    <li>You pay per business, monthly or yearly, and can cancel any time.</li>
    <li>You’re responsible for the people and AI assistants you give access to.</li>
    <li>The code is open source. These terms cover only the version we host.</li>
  </ul>
</section>

<h2>1. The service</h2>
<p>Common Kit hosts apps for small businesses, such as Common Growth, at commonkit.app and its subdomains (the “service”). Some apps are still in development, so features will change, and some may be added, changed or removed.</p>
<p>Every app is also open source. Your use of the code itself is governed by its license (the GNU Affero General Public License, version 3), not by these terms. If you run the apps yourself, these terms don’t apply to that installation.</p>

<h2>2. Accounts</h2>
<ul>
  <li>You must be at least 18 and able to agree to these terms. If you sign up for a company, you agree on its behalf and confirm you’re allowed to.</li>
  <li>Give us accurate details and keep your password safe. Tell us at <a href={`mailto:${supportEmail}`}>{supportEmail}</a> if you think someone else has used your account.</li>
  <li>An <strong>organization</strong> is the account that pays. It holds one <strong>workspace</strong> per business. Its owners and admins decide who gets access.</li>
  <li><strong>Running apps for clients:</strong> if you set up a workspace for a business you don’t own, you confirm that the business has agreed, and that you may connect its accounts and data.</li>
</ul>

<h2>3. People and AI assistants you give access to</h2>
<p>You can invite people, and connect AI assistants and API keys, to work in your workspaces. Anything they do there counts as done by your organization, so give access only to people and tools you trust, and remove it when it’s no longer needed. Connecting or removing accounts and keys always takes a person, never an assistant.</p>

<h2>4. Your data</h2>
<ul>
  <li><strong>It stays yours.</strong> You own what you put into the service and what comes in from accounts you connect (“your data”).</li>
  <li><strong>What you let us do with it:</strong> store, process and display it, and send it to our service providers, only as needed to run the service for you, as our <a href="/legal/privacy/">privacy policy</a> describes.</li>
  <li><strong>Your responsibility:</strong> you confirm you have the right to give us your data, and to connect each account you connect.</li>
  <li><strong>Taking it with you:</strong> you can get your data through the app and its API at any time.</li>
</ul>
<p>If you send us ideas or feedback, we may use them freely, with no obligation to you.</p>

<h2>5. Accounts and services you connect</h2>
<p>The service reads data from outside services you connect, such as Google, Meta, Shopify, OpenRouter and DataForSEO. Your use of those services is governed by their own terms. We aren’t responsible for their data being late, wrong or unavailable, or for changes they make that stop a feature working. When you use your own key for a paid service, that service bills you directly, at its prices.</p>

<h2>6. Recommendations</h2>
<p>The service suggests what to do and writes briefs for doing it. It doesn’t change your website, ads or store; you or someone you choose decides what to carry out. Suggestions are written with the help of AI and can be wrong or incomplete. Check them before acting, especially anything involving money, legal matters or your customers. We don’t promise any particular ranking, traffic or sales.</p>

<h2>7. Acceptable use</h2>
<p>Don’t use the service to:</p>
<ul>
  <li>break the law or anyone’s rights, or connect accounts or data you’re not allowed to use;</li>
  <li>send spam or harmful content, or harass anyone;</li>
  <li>try to get into data or accounts that aren’t yours, or test, scan or attack the service without our written permission;</li>
  <li>overload the service, get around its limits, or resell it without our agreement;</li>
  <li>use free trials to avoid paying, for example by creating several organizations.</li>
</ul>

<h2>8. Prices and payment</h2>
<ul>
  <li><strong>Free trial:</strong> each organization gets one {trialDays}-day free trial, with no card needed.</li>
  <li><strong>Price:</strong> you pay for each workspace, at the prices on our <a href="/pricing/">pricing page</a> when you subscribe. Prices don’t include sales tax, which we add where we must.</li>
  <li><strong>Renewal:</strong> subscriptions renew automatically each month or year until you cancel. Adding or removing workspaces or apps changes your bill; we show the change before you confirm it.</li>
  <li><strong>Included AI and search data:</strong> paid plans include a monthly amount, which resets each month and doesn’t roll over. Past it, you can connect your own account with the provider. We never add usage charges to your bill.</li>
  <li><strong>Payments</strong> are taken by Stripe. If a payment fails, paid features pause when the period you paid for ends, and start again as soon as you pay. Nothing is deleted while they’re paused.</li>
  <li><strong>Refunds:</strong> you can cancel any time, and you keep access until the end of the period you’ve paid for. We don’t refund partial periods, unless the law requires it.</li>
  <li><strong>Price changes:</strong> we’ll email you at least 30 days before a price change affects you, and it applies from your next renewal.</li>
</ul>

<h2>9. Referral credit</h2>
<p>When a business you refer starts paying, you earn credit worth {referralShare}% of what it pays, before tax, for its first 12 months. Credit is applied to your own Common Kit bill; it isn’t cash, and can’t be transferred or exchanged. You can’t refer your own organization or earn credit by misleading anyone. We may withhold credit gained by abuse, and may change or end the program for future referrals with notice.</p>

<h2>10. Cancelling and closing your account</h2>
<ul>
  <li>You can cancel your subscription at any time on your organization’s Billing page. After it ends, your data stays and your reports stay readable.</li>
  <li>To delete your account or a workspace and its data, email <a href={`mailto:${supportEmail}`}>{supportEmail}</a>.</li>
  <li>We may suspend or close an account that seriously or repeatedly breaks these terms, or when the law requires it. Unless that would cause harm or break the law, we’ll warn you first and give you a chance to fix it and to take your data with you.</li>
  <li>If we ever stop offering the service, we’ll give you at least 60 days’ notice to take your data with you, and refund any period you’ve paid for but can’t use. Because the apps are open source, you can also keep running them yourself.</li>
</ul>

<h2>11. Our work</h2>
<p>We work to keep the service available, secure and backed up, but it may sometimes be down, for example for maintenance. Apart from the open-source code, which its license covers, the service, our name and logos belong to us.</p>

<h2>12. Disclaimer</h2>
<p>We provide the service “as is” and “as available”. As far as the law allows, we disclaim all warranties not stated in these terms, including fitness for a particular purpose and that the service will be uninterrupted or error-free.</p>

<h2>13. Limit on our liability</h2>
<p>As far as the law allows, neither of us is liable to the other for lost profits, revenue or data, or for indirect, special or consequential damages. Our total liability for any claim about the service is limited to the greater of what you paid us in the 12 months before the claim, or $100. These limits don’t apply where the law doesn’t allow them.</p>

<h2>14. Claims against us caused by you</h2>
<p>If someone makes a claim against us because of your data, or your breaking these terms or the law, you’ll cover our reasonable costs of it.</p>

<h2>15. Changes to these terms</h2>
<p>If we change these terms in a way that matters, we’ll email account owners at least 30 days before the change takes effect. If you keep using the service after that, the new terms apply; if you don’t agree, you can cancel.</p>

<h2>16. General</h2>
<ul>
  <li>The laws of {governingState}, USA, govern these terms, and disputes go to its courts, except where your local law says otherwise.</li>
  <li>These terms and our privacy policy are the whole agreement between us about the service. If one part can’t be enforced, the rest still applies.</li>
  <li>Not enforcing a part of these terms isn’t a waiver of it. You may not transfer these terms without our agreement; we may transfer them to whoever takes over the service.</li>
  <li>Neither of us is responsible for delays caused by events outside our reasonable control.</li>
</ul>

<h2>Contact</h2>
<p>Questions about these terms: <a href={`mailto:${supportEmail}`}>{supportEmail}</a>.</p>
