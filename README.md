# Proxy Integration With Node-Fetch

[![Oxylabs promo code](https://raw.githubusercontent.com/oxylabs/product-integrations/refs/heads/master/Affiliate-Universal-1090x275.png)](https://oxylabs.io/pages/gitoxy?utm_source=github&utm_medium=referral&utm_content=proxies-with-node-fetch&utm_campaign=banner&groupid=877)

<a href="https://oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=proxies-with-node-fetch&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/🚀_Get_Started-FF6B35?style=for-the-badge" alt="Get started"></a>
<a href="https://developers.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=proxies-with-node-fetch&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/📚_Documentation-4A90E2?style=for-the-badge" alt="Documentation"></a>
<a href="https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=proxies-with-node-fetch&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/📊_Dashboard-2EA44F?style=for-the-badge" alt="Dashboard"></a>
<a href="https://discord.gg/Pds3gBmKMH"><img src="https://img.shields.io/badge/💬_Discord-5865F2?style=for-the-badge" alt="Discord"></a>
<a href="https://www.youtube.com/@oxylabs"><img src="https://img.shields.io/badge/▶️_YouTube-FF0000?style=for-the-badge" alt="YouTube"></a>

Follow this guide to learn how to use Node-Fetch with proxy servers. You'll see how to integrate Node-Fetch with Oxylabs' [Residential](https://oxylabs.io/products/residential-proxy-pool?utm_source=github&utm_medium=referral&utm_content=proxies-with-node-fetch&groupid=877) and [Datacenter Proxies](https://oxylabs.io/products/datacenter-proxies?utm_source=github&utm_medium=referral&utm_content=proxies-with-node-fetch&groupid=877), as well as [Web Unblocker](https://oxylabs.io/products/web-unblocker?utm_source=github&utm_medium=referral&utm_content=proxies-with-node-fetch&groupid=877), but the steps apply to most proxy services. The guide is also available on the [Oxylabs website](https://oxylabs.io/resources/integrations/node-fetch?utm_source=github&utm_medium=referral&utm_content=proxies-with-node-fetch&groupid=877).

- [What is node-fetch, and why route it through a proxy?](#what-is-node-fetch-and-why-route-it-through-a-proxy)
- [Requirements](#requirements)
  * [Node fetch code example](#node-fetch-code-example)
- [Integrating proxies](#integrating-proxies)
  * [Residential Proxies](#residential-proxies)
  * [Datacenter Proxies](#datacenter-proxies)
  * [Web Unblocker](#web-unblocker)
- [Testing proxies](#testing-proxies)
  * [How to rotate proxies with node fetch](#how-to-rotate-proxies-with-node-fetch)
  * [Selecting a proxy randomly](#selecting-a-proxy-randomly)
  * [Iterating over the proxy list](#iterating-over-the-proxy-list)
- [Practical use cases](#practical-use-cases)
- [Why choose Oxylabs?](#why-choose-oxylabs)
- [FAQ](#faq)
- [Learn more](#learn-more)
- [Contacts](#contacts)


## What is node-fetch, and why route it through a proxy?

`node-fetch` brings the browser's `fetch` API to Node.js: the same `fetch(url).then(res =>
res.text())` you would write in a page, running on the server. It is small, familiar and has no
proxy support of its own — which is the one thing worth knowing before you start.

Proxy support comes from an agent. You create an HTTP or HTTPS proxy agent pointed at the proxy
endpoint with your credentials, pass it as the `agent` option, and every request made with that
agent leaves through the proxy. From there the choice is which endpoint to use:
[Residential Proxies](https://oxylabs.io/products/residential-proxy-pool?utm_source=github&utm_medium=referral&utm_content=proxies-with-node-fetch&groupid=877) for consumer-facing targets,
[Datacenter Proxies](https://oxylabs.io/products/datacenter-proxies?utm_source=github&utm_medium=referral&utm_content=proxies-with-node-fetch&groupid=877) for volume and speed, or
[Web Unblocker](https://oxylabs.io/products/web-unblocker?utm_source=github&utm_medium=referral&utm_content=proxies-with-node-fetch&groupid=877) when you would rather not manage either.

## Requirements

The first step is installing node.js if you don't have it. Head over to the [downloads](https://nodejs.org/en/download/) page of nodejs.org and download Node. 

The next step is to install the node-fetch package. To install this package, we can use the Node Package Manager tool.

**Important note:** Node Fetch from version 3 is an ESM-only module. In this tutorial, we will be using version 2 so that it remains compatible with CommonJS.

Open the terminal and navigate to the directory where you want to keep your source code. After that, run the following command to install `node-fetch`:

```bash
npm install node-fetch@2 https-proxy-agent
```

### Node fetch code example

Create a new file and save it as `check-ip.js`.

Then, load the node-fetch module. To load the module, add the following line of code:

```node
const fetch = require("node-fetch");
```

You can now use either the `then-catch` syntax as follows:

```node
fetch("https://ip.oxylabs.io/location")
  .then((response) => response.text())
  .then((data) => console.log(data))
  .catch((error) => console.error(error));
```

Alternatively, you can use the newer `try-catch` syntax as follows:

```node
(async () => {
  try {
    const response = await fetch("https://ip.oxylabs.io/location");
    const data = await response.text();
    console.log(data);
  } catch (e) {
    console.error(e.message);
  }
})();
```

Save this file and open the terminal. Enter the following command to run it:

```bash
node check-ip.js
```
The output is your IP address.

## Integrating proxies

To use proxies, we first need to load the `https-proxy-agent` package. 

Create a new file and save it as `proxies.js`. Add the following lines to load both the required packages:

```node
const fetch = require('node-fetch');
const { HttpsProxyAgent } = require('https-proxy-agent');
```

Next, we must create a variable for the http or https proxy URL. 

Most proxy servers, such as Oxylabs' Residential and Datacenter proxy servers, require you to authenticate via credentials. In such cases, you can construct the http proxy user as follows:

```node
const proxyUrl = `http://${username}:${password}@${proxyServer}`;
```

We are using three other local variables to create the proxy URL here. These local variables store your **username**, **password**, and **proxy server**.

### Residential Proxies

The following example shows how the `https` proxy or the `http` proxy URL would be for Oxylabs Residential Proxies:

```node
const proxyUrl = `http://USERNAME:PASSWORD@pr.oxylabs.io:7777`;
```

Here, `USERNAME` and `PASSWORD` are your Oxylabs proxy user's credentials.

Here, you can use country-specific entries. For example, if you use the proxy server as `au-pr.oxylabs.io:40000` instead of `pr.oxylabs.io:7777`, you'll get an IP in Australia. 

Please see our [documentation](https://developers.oxylabs.io/products/proxies/residential-proxies/location-settings/select-country?utm_source=github&utm_medium=referral&utm_content=proxies-with-node-fetch&groupid=877) for a complete list of country-specific entry nodes and sticky session details.

To reach several markets from one proxy URL, keep the rotating endpoint and list up to 20 ISO 3166-1 alpha-2 country codes in the `cc` parameter of the username:

```node
const proxyUrl = `http://USERNAME-cc-DE,FR,GB,US,LT:PASSWORD@pr.oxylabs.io:7777`;
```

Exit nodes are spread across the listed countries in proportion to the pool available in each, and city, state, ZIP and ASN targeting do not apply alongside a country list. Multiple country selection covers Residential and Mobile Proxies; see the [location settings documentation](https://developers.oxylabs.io/products/proxies/residential-proxies/location-settings?utm_source=github&utm_medium=referral&utm_content=proxies-with-node-fetch&groupid=877).

### Datacenter Proxies
The following table summarizes the proxy server configuration for Datacenter Proxies.

| Proxies                                     | Proxy type      | Proxy address         | Port   | User credentials                         | Notes               |
|---------------------------------------------|-----------------|-----------------------|--------|------------------------------------------|---------------------|
| Enterprise Dedicated Datacenter Proxies     | `HTTP` or `SOCKS5` | A `selected IP` from the acquired list | `60000`  | Oxylabs proxy user’s username and password | Purchase via sales |
| Self-Service Dedicated Datacenter Proxies   | `HTTP` or `HTTPS`  | `ddc.oxylabs.io`       | `8001`   | Oxylabs proxy user’s username and password | Purchase via the [dashboard](https://dashboard.oxylabs.io/en/?utm_source=github&utm_medium=referral&utm_content=proxies-with-node-fetch&groupid=877). |
| Datacenter Proxies                   | `HTTP`             | `dc.oxylabs.io`     | `8000`  | Oxylabs proxy user’s username and password | Purchase via the [dashboard](https://dashboard.oxylabs.io/en/?utm_source=github&utm_medium=referral&utm_content=proxies-with-node-fetch&groupid=877). |


- For **Enterprise Dedicated Datacenter Proxies**, you’ll have to choose an IP address from [the acquired list](https://developers.oxylabs.io/products/proxies/dedicated-datacenter-proxies/enterprise/proxy-lists?utm_source=github&utm_medium=referral&utm_content=proxies-with-node-fetch&groupid=877)..

- For **Self-Service Dedicated Datacenter Proxies**, the port indicates [the sequential number](https://developers.oxylabs.io/products/proxies/dedicated-datacenter-proxies/self-service/proxy-list?utm_source=github&utm_medium=referral&utm_content=proxies-with-node-fetch&groupid=877). of an IP address from the acquired list.

- For **Datacenter Proxies**, you can also use country-specific entries. For instance, if you want to access IPs from specific locations, you have to provide a country – parameter with a two letter country code in your username. For example, if you want to use United States country parameter, add country-US. For more information and the entire list of country-specific entries refer to our documentation [documentation](https://developers.oxylabs.io/products/proxies/datacenter-proxies/select-country?utm_source=github&utm_medium=referral&utm_content=proxies-with-node-fetch&groupid=877) 

### Web Unblocker

When it comes to Web Unblocker, you have to use the `unblock.oxylabs.io:60000` endpoint and **ignore the SSL certificate**. It supports `HTTP` and `HTTPS` connection protocols. You can also connect to various [geo-locations](https://developers.oxylabs.io/products/web-unblocker/making-requests/geo-location?utm_source=github&utm_medium=referral&utm_content=proxies-with-node-fetch&groupid=877)., use [Custom Browser Instructions](hhttps://developers.oxylabs.io/products/web-unblocker/custom-browser-instructions?utm_source=github&utm_medium=referral&utm_content=proxies-with-node-fetch&groupid=877), and utilize other functionalities by sending them as request headers. Visit the [documentation](https://developers.oxylabs.io/products/web-unblocker?utm_source=github&utm_medium=referral&utm_content=proxies-with-node-fetch&groupid=877). to learn more.

## Testing proxies

Now, it's time to test the proxies. This step would be the same for both Residential Proxies and Datacenter Proxies.

Create an instance of the `HttpsProxyAgent` class. The constructor of this class takes the proxy URL we have just created:

```node
const proxyAgent = new HttpsProxyAgent(proxyUrl);
```

Finally, we can send this proxy agent to one of the optional parameters of the fetch method—agent. This agent represents an http(s) agent instance, which we have created using the http-proxy-agent package.

Putting together everything, the node fetch proxy code looks as follows:

```node
const fetch = require('node-fetch');
const { HttpsProxyAgent } = require('https-proxy-agent'); 

const proxyUrl = `http://USERNAME:PASSWORD@pr.oxylabs.io:7777`;

(async () => {
  try {
    const proxyAgent = new HttpsProxyAgent(proxyUrl);
    const response = await fetch('https://ip.oxylabs.io/location', {
      agent: proxyAgent,
    });
    const data = await response.text();
    console.log(data);
  } catch (e) {
    console.error(e.message);
  }
})();
```
You can run this code to see the IP of the proxy address.

If you want to integrate **Web Unblocker**, you must _ignore the SSL certificate_ by adding an additional line before the `fetch()` function:

```node
(async () => {
  try {
    const proxyAgent = new HttpsProxyAgent(proxyUrl);
    process.env['NODE_TLS_REJECT_UNAUTHORIZED'] = 0;
```

### How to rotate proxies with node fetch
Notably, while using proxies, most websites will ban the IP if you use the same proxy. The solution is to rotate the IPs.

Oxylabs Residential Proxies perform proxy rotation automatically and don't require external rotation.

Our Residential Proxies can either randomly change the proxy address for each request or use the same proxy IP for up to 24 hours. Datacenter Proxies also offer the above mentioned options but can keep the same IP indefinitely.

See our documentation for [Residential](https://developers.oxylabs.io/products/proxies/residential-proxies?utm_source=github&utm_medium=referral&utm_content=proxies-with-node-fetch&groupid=877). and [Datacenter Proxies](https://developers.oxylabs.io/products/proxies/datacenter-proxies?utm_source=github&utm_medium=referral&utm_content=proxies-with-node-fetch&groupid=877) to find out more.

Dedicated Datacenter Proxies don't have an in-built rotation feature, but they can be implemented with our [Proxy Rotator](https://oxylabs.io/features/proxy-rotator?utm_source=github&utm_medium=referral&utm_content=proxies-with-node-fetch&groupid=877). With this tool, you can easily automate the rotation of our Dedicated Datacenter Proxies.

### Selecting a proxy randomly 
Assuming you have a [proxy list](https://developers.oxylabs.io/products/proxies/dedicated-datacenter-proxies/self-service/proxy-list?utm_source=github&utm_medium=referral&utm_content=proxies-with-node-fetch&groupid=877), you can use the following code to rotate the proxies from the given proxy list. Within the example, we run the code three times, each time picking one of the proxies randomly.

```node
const fetch = require("node-fetch");
const { HttpsProxyAgent } = require('https-proxy-agent'); 

proxyUrls =[
  '127.0.0.1:60000',
  '127.0.0.2:60000',
  '127.0.0.3:60000'
]; 

(async () => {
  try {
    for (let i = 0; i < 3; i++) {
      const randomIndex = Math.floor(Math.random() * proxyUrls.length); // Generate a random index
      const proxyAgent = new HttpsProxyAgent(proxyUrls[randomIndex]); // Select a proxy URL using the random index
      const response = await fetch("https://ip.oxylabs.io/location", {
        agent: proxyAgent,
      });
      const data = await response.text();
      console.log(data);
    }
  } catch (e) {
    console.error(e.message);
  }
})();
```

### Iterating over the proxy list
You can modify the above code so that it goes over all the proxies in a sequence too:

```node
(async () => {
  try {
    for (let i = 0; i < proxyUrls.length; i++) {
      const proxyAgent = new HttpsProxyAgent(proxyUrls[i]);
      const response = await fetch("https://ip.oxylabs.io/location", {
        agent: proxyAgent,
      });
      const data = await response.text();
      console.log(data);
    }
  } catch (e) {
    console.error(e.message);
  }
})();
```

## Practical use cases

| Use case | What it covers |
| --- | --- |
| A plain request | `node-fetch` used on its own, as the baseline the rest builds on |
| Residential proxies | The rotating entry node reached through an HTTPS proxy agent |
| Datacenter proxies | Shared and dedicated endpoints, with their ports and credentials |
| Web Unblocker | The managed endpoint, including the certificate setting it needs |
| Verification | A request to an IP echo service, confirming which address traffic leaves from |
| Rotation | A proxy chosen at random, and a loop that walks a whole list in turn |

## Why choose Oxylabs?

- **One of the largest proxy pools on the market:** 175M+ residential IPs across 195 countries, with country, city, state, ZIP, ASN and coordinate-level targeting.
- **Protocols you already use:** HTTP, HTTPS and SOCKS5, authenticated with a username and password or by whitelisting your IP.
- **Stability you can plan around:** an average 99.9% uptime, with 24/7 system maintenance by in-house engineers.
- **Ethically sourced:** the residential pool is built from informed, consenting participants, and Oxylabs is a founding member of the Ethical Web Data Collection Initiative.
- **Support around the clock:** 24/7 support, trusted by 15,000+ clients globally.

To evaluate our products before purchasing, you may request a free trial by submitting an inquiry. Free trials are subject to approval and involve no upfront commitment.

## FAQ

### Why does `node-fetch` ignore my `HTTP_PROXY` variable?

Because it has no built-in proxy handling at all — environment variables are not read. The proxy has to be supplied explicitly as an `agent` on each request, which is what the examples below do.

### Which agent package should I use?

An HTTPS proxy agent for `https://` targets and an HTTP one for `http://`. Mixing them is the most common cause of a connection that hangs or fails the TLS handshake.

### Residential, datacenter or Web Unblocker?

Datacenter proxies are the cheapest and fastest for targets that do not examine the address. Residential proxies come from real devices and suit consumer-facing and location-sensitive pages. [Web Unblocker](https://oxylabs.io/products/web-unblocker?utm_source=github&utm_medium=referral&utm_content=proxies-with-node-fetch&groupid=877) is the managed option — one endpoint, with the access handling on the service's side.

### How do I check which IP my request went out from?

Send a request to `https://ip.oxylabs.io/location` through the same agent and print the response. It reports the address the request arrived from, which is the quickest confirmation that the agent is wired up correctly.

### Should I rotate on every request?

Only if the target requires it. A rotating entry node already changes the exit IP per request without any code on your side; an explicit list is for when you need to control which address is used, or to keep one address for a sequence of related requests.

## Learn more

- [Web API](https://oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=proxies-with-node-fetch&groupid=877) — managed fetching, rendering and parsing, and its [documentation](https://developers.oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=proxies-with-node-fetch&groupid=877)
- [node-fetch integration](https://oxylabs.io/resources/integrations?utm_source=github&utm_medium=referral&utm_content=proxies-with-node-fetch&groupid=877) and the [proxies documentation](https://developers.oxylabs.io/products/proxies?utm_source=github&utm_medium=referral&utm_content=proxies-with-node-fetch&groupid=877)
- [Residential Proxies](https://oxylabs.io/products/residential-proxy-pool?utm_source=github&utm_medium=referral&utm_content=proxies-with-node-fetch&groupid=877), [Datacenter Proxies](https://oxylabs.io/products/datacenter-proxies?utm_source=github&utm_medium=referral&utm_content=proxies-with-node-fetch&groupid=877) and [Web Unblocker](https://oxylabs.io/products/web-unblocker?utm_source=github&utm_medium=referral&utm_content=proxies-with-node-fetch&groupid=877)
- [Rotating proxies with JavaScript](https://github.com/oxylabs/rotating-proxies-javascript) and [proxy integration guides](https://github.com/oxylabs/proxy-integrations)
- [Pricing](https://oxylabs.io/pricing/residential-proxy-pool?utm_source=github&utm_medium=referral&utm_content=proxies-with-node-fetch&groupid=877)
- [Web scraping tutorials](https://github.com/oxylabs/web-scraping-tutorials) — the full index of Oxylabs tutorial repositories

## Contacts

If you have questions or need support, reach out at [support@oxylabs.io](mailto:support@oxylabs.io), through live chat on the [Oxylabs Dashboard](https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=proxies-with-node-fetch&groupid=877), or join our [Discord community](https://discord.gg/Pds3gBmKMH). You can also watch on [YouTube](https://www.youtube.com/@oxylabs) and follow Oxylabs on [GitHub](https://github.com/oxylabs). For enterprise inquiries, contact your dedicated account manager.
