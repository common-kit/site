<script lang="ts">
  import Seo from '#lib/Seo.svelte';
  import { legal } from '#lib/legal.ts';

  const { entity, privacyEmail, databaseHost } = legal;

  const providers = [
    { name: 'Vercel', does: 'Hosts our website and apps', gets: 'Everything you send to the apps, in transit, and technical logs' },
    { name: databaseHost, does: 'Hosts our database', gets: 'The data you store in the apps' },
    { name: 'Stripe', does: 'Takes payments and works out sales tax', gets: 'Your name, email, billing address and card' },
    { name: 'Resend', does: 'Sends account emails, such as password resets', gets: 'Your email address and the email we send' },
    { name: 'OpenRouter, and the AI model it sends a request to', does: 'Writes summaries and recommendations', gets: 'Facts about your business (see “AI”)' },
    { name: 'DataForSEO', does: 'Supplies search rankings and keyword data', gets: 'Your website address, keywords and competitors you track' }
  ];
</script>

<Seo
  title="Privacy policy · Common Kit"
  description="What Common Kit collects, why, who we share it with, and how to get it deleted."
  path="/legal/privacy/"
/>

<h1>Privacy policy</h1>
<p class="lede">This explains what we collect when you use Common Kit, why, and what you can do about it.</p>

<section class="summary" aria-labelledby="short-version">
  <h2 id="short-version">The short version</h2>
  <ul>
    <li>We collect what we need to run the apps for you, and nothing for advertising.</li>
    <li>We never sell your data, and we don’t use it to train AI models.</li>
    <li>Accounts you connect, such as Google, are read-only wherever the provider allows it.</li>
    <li>If you run the apps yourself, your data never reaches us.</li>
    <li>Email <a href={`mailto:${privacyEmail}`}>{privacyEmail}</a> to see, export or delete your data.</li>
  </ul>
</section>

<h2>Who we are, and what this covers</h2>
<p>“Common Kit”, “we” and “us” mean {entity}. This policy covers this website (commonkit.app) and the apps we host for you, such as Common Growth at growth.commonkit.app.</p>
<p>Every Common Kit app is also open source. If you or someone you hire runs an app on your own server, we don’t host it and receive none of its data. Whoever runs that server is responsible for it, and this policy doesn’t apply.</p>
<p>In the apps, each business has its own <strong>workspace</strong>. Workspaces belong to an <strong>organization</strong>, which is the account that pays. If you run apps for a client, you’re handling their data, and you should tell them how. When we store a business’s data for its organization, we do so on that organization’s behalf.</p>

<h2>What we collect</h2>
<h3>What you give us</h3>
<ul>
  <li><strong>Your account:</strong> your name, email address and password. We store only a scrambled form of your password that can’t be turned back into it.</li>
  <li><strong>Your business:</strong> what you tell us about it, such as its website, what it sells, its competitors and the questions you want tracked.</li>
  <li><strong>Keys you add:</strong> keys for services like OpenRouter, DataForSEO or Shopify. We encrypt them and never show them again.</li>
  <li><strong>Billing details:</strong> your billing name, email and address. You enter card details on Stripe’s page, and we never see or store them.</li>
  <li><strong>Messages to us:</strong> anything you send when you ask for help.</li>
</ul>

<h3>What comes from accounts you connect</h3>
<p>You choose which outside accounts to connect, and you can disconnect any of them at any time in Settings → Connections. Depending on the app and what you connect, that includes:</p>
<ul>
  <li><strong>Google Search Console:</strong> the searches that show your site, with clicks, impressions and positions.</li>
  <li><strong>Google Analytics:</strong> visits, pages, traffic sources and conversions, as totals. We don’t receive individual visitors’ identities.</li>
  <li><strong>Google Ads and Meta ads:</strong> campaigns, spend and results.</li>
  <li><strong>Shopify:</strong> sales totals and products. We don’t store your customers’ names, emails, addresses or individual orders.</li>
  <li><strong>The email address</strong> of each Google or Meta account you connect, so you can tell them apart.</li>
</ul>
<p>We also read your public website, as a search engine would, to check it for problems.</p>

<h3>What we collect as you use the apps</h3>
<ul>
  <li><strong>Usage records:</strong> each paid data or AI request, what it cost, and which feature made it, so you can see and limit your spending. We keep these for 13 months, and monthly totals for as long as your workspace exists.</li>
  <li><strong>Technical logs:</strong> your IP address, browser and the pages you request, which our host records to keep the service running and secure.</li>
  <li><strong>Activity by AI assistants:</strong> when you connect an assistant, we record which assistant acted, so you can see and remove its access.</li>
</ul>

<h3>Cookies</h3>
<p>We use only the cookies the service needs: one that keeps you signed in, and, if you arrive through someone’s referral link, one that remembers their code for 90 days. This website has no analytics or advertising cookies.</p>

<h2>How we use it</h2>
<ul>
  <li>To run the apps: show your reports, check your site, write summaries and recommend what to do next.</li>
  <li>To bill you, and to credit whoever referred you.</li>
  <li>To send emails you need, such as password resets and billing notices.</li>
  <li>To help you when you ask, and to fix problems.</li>
  <li>To keep the service secure and prevent abuse.</li>
  <li>To meet legal duties.</li>
</ul>
<p>We don’t sell your data, share it for advertising, or use it to build profiles of you. Our staff look at a workspace’s data only when you ask us to, when it’s needed for security or to fix a problem, or when the law requires it.</p>

<h2>AI</h2>
<p>Some features use an AI model to write summaries and recommendations. To do that, we send it facts about your business: your business profile, what we read on your public website, and your own numbers (search, analytics, ad results, and sales as totals).</p>
<p>We never send passwords, keys, payment details, or your customers’ personal details. We don’t use your data to train AI models. On our account, we send requests only to AI providers that don’t keep them or train on them. If you add your own AI key, that provider’s own terms apply to the requests made with it.</p>

<h2>Google user data</h2>
<p>When you connect a Google account, we ask only for the access a feature needs:</p>
<ul>
  <li><strong>Search Console</strong> (read-only): your site’s search performance.</li>
  <li><strong>Google Analytics</strong> (read-only): your site’s visitor totals.</li>
  <li><strong>Google Ads:</strong> your campaign results. Google offers no read-only option for Ads, but we only read; we never create, change or pay for ads.</li>
  <li><strong>Your email address:</strong> to show which Google account is connected.</li>
</ul>
<p>We use this data only to show it to you and to give you the summaries, reports and recommendations you ask for. We don’t use it for advertising, sell it, or use it to train AI models. We share it only with the service providers below that we need to run those features, and when the law requires it.</p>
<p>Common Kit’s use and transfer to any other app of information received from Google APIs will adhere to the <a href="https://developers.google.com/terms/api-services-user-data-policy" rel="noopener">Google API Services User Data Policy</a>, including the Limited Use requirements.</p>
<p>You can remove our access at any time by disconnecting the account in Settings → Connections or at <a href="https://myaccount.google.com/permissions" rel="noopener">myaccount.google.com/permissions</a>. When you disconnect, we delete the tokens we held for that account.</p>

<h2>Who we share it with</h2>
<p>We use these companies to run the service. Each gets only what it needs for its job, and may use it only for that job.</p>
<table>
  <thead><tr><th>Company</th><th>What it does for us</th><th>What it gets</th></tr></thead>
  <tbody>
    {#each providers as provider (provider.name)}
      <tr><td>{provider.name}</td><td>{provider.does}</td><td>{provider.gets}</td></tr>
    {/each}
  </tbody>
</table>
<p>We also share data when you ask us to, for example with an AI assistant you connect, and when the law requires it. If we’re ever sold or merged, your data would pass to the new owner under this policy, and we’d tell you first.</p>

<h2>Who in your organization can see what</h2>
<p>Owners and admins of an organization can see every workspace in it. Other people see only the workspaces they’re added to. Each workspace’s data is kept apart in our database, not just hidden by the app.</p>

<h2>How long we keep it</h2>
<ul>
  <li>Your account and workspaces: for as long as you keep them.</li>
  <li>A workspace you remove: kept so you can restore it, until you ask us to delete it.</li>
  <li>If you stop paying: your data stays, and your reports stay readable.</li>
  <li>Usage records: 13 months; monthly totals for as long as the workspace exists.</li>
  <li>Billing records: as long as tax law requires.</li>
</ul>
<p>When you ask us to delete your account or a workspace, we delete it within 30 days, and it leaves our backups within 90 days after that.</p>

<h2>Keeping it safe</h2>
<p>We encrypt data on its way to and from us, and encrypt the keys and sign-ins you connect before storing them. Each workspace’s data is separated in the database itself. No system is perfectly secure, so if something goes wrong that affects your data, we’ll tell you promptly.</p>

<h2>Your choices and rights</h2>
<ul>
  <li><strong>See or export your data:</strong> through the app and its API at any time, or email us.</li>
  <li><strong>Correct it:</strong> in the app, or email us.</li>
  <li><strong>Delete it:</strong> email us and we’ll delete your account or a workspace.</li>
  <li><strong>Disconnect an account:</strong> in Settings → Connections at any time.</li>
</ul>
<p>Depending on where you live, such as California or the EU, you may have further rights, including to object to how we use your data or to complain to a regulator. We honor them for everyone, wherever you live. We won’t treat you differently for using them.</p>
<p>If you’re a business’s customer and a business using Common Kit holds your data, contact that business first; we’ll help them answer you.</p>

<h2>Children</h2>
<p>Common Kit is for businesses. It isn’t meant for anyone under 16, and we don’t knowingly collect their data.</p>

<h2>Where your data is stored</h2>
<p>We store data in the United States. If you use Common Kit from elsewhere, your data travels there.</p>

<h2>Changes to this policy</h2>
<p>If we change this policy in a way that matters, we’ll email account owners and post the change here before it takes effect.</p>

<h2>Contact</h2>
<p>Questions or requests: <a href={`mailto:${privacyEmail}`}>{privacyEmail}</a>.</p>
