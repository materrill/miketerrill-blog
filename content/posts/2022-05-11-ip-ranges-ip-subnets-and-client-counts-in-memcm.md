---
title: "IP Ranges, IP Subnets and Client Counts in MEMCM"
date: "2022-05-11T21:10:23-07:00"
lastmod: "2022-05-11T21:12:42-07:00"
url: "/2022/05/11/ip-ranges-ip-subnets-and-client-counts-in-memcm/"
slug: "ip-ranges-ip-subnets-and-client-counts-in-memcm"
wp_id: 1442
categories: ["ConfigMgr"]
tags: ["ConfigMgr", "IP Range", "IP Subnet", "SQL"]
description: "Boundaries are used in Boundary Groups in Configuration Manager, which in turn are used for site assignment and site system/content location. There are multiple ways to configure Boundaries, this can be done with IP..."
comments: true
---

<p class="wp-block-paragraph">Boundaries are used in Boundary Groups in Configuration Manager, which in turn are used for site assignment and site system/content location. There are multiple ways to configure Boundaries, this can be done with IP Subnets, AD Sites, IPv6 prefix, IP range and lastly VPN. I work in a 419K seat global environment, which means we have a CAS and three Primary Sites. A few years ago, when we migrated to a new hierarchy, I somehow got the job of doing the boundaries. Even after being in this environment for several years, I still could not tell you how many IP Subnets there are in total. </p>



<p class="wp-block-paragraph">Luckily, Microsoft made vast performance improvements in using IP Ranges, so this seemed like an easy way to do boundary management. Starting at 0.0.0.0 and going up to 255.255.255.255. Simple, right? Well, not so fast. We like to keep our sites in balance as much as possible for performance reasons, and for this reason it is important to keep these ranges split up as evenly as possible. If you have ever tried to determine how many clients are in a particular IP Range, you probably banged your head a little (and it wasn&#8217;t because of the music you were listening to at the time).</p>



<p class="wp-block-paragraph">Luckily, there is a nice little function already in CM that can be used for this task and a quick SQL query looks like this:</p>



<pre class="wp-block-code"><code>--Count of IP Addresses in an IP range<br>SELECT Count(IP_Addresses0) AS &#091;Count]<br>FROM v_RA_System_IPAddresses<br>WHERE<br>(&#091;dbo].fnGetNumericIPAddress(IP_Addresses0)<br>BETWEEN &#091;dbo].fnGetNumericIPAddress('192.168.5.1')<br>AND &#091;dbo].fnGetNumericIPAddress('192.168.7.255') )</code></pre>



<p class="wp-block-paragraph">In my lab at home (which is not nearly as impressive as work), I get 12 clients returned in this IP range. Now, you are probably saying to yourself &#8216;well, this is nice and all but I don&#8217;t have multiple Primary Sites&#8217;. Have you ever had the need to build a collection query using IP subnets but all you have is a list of an IP range? You could use a &#8216;like&#8217; operator in your collection query, but this can be really expensive on coll eval. </p>



<p class="wp-block-paragraph">In order to achieve more performance optimizations, we decided it would be best to average out the physical clients and virtual clients across the three sites. One of our sites always had more of a back log come Monday and it turned out it had the bulk of laptops and desktops and very few virtual machines. This meant more tweaking of the IP Ranges and setting up collections to gradually target a baseline to them to get them to move sites. In other words, don&#8217;t attempt to move 15K+ clients from one site to another in one go. It will likely turn into a long day and probably a bad day as well. This is where the IP subnet-based collection queries come into play. I had a count of clients in a particular range (and yes, 15K+ were in one of those ranges that needed to be moved) but it was such a big range that even using the &#8216;like&#8217; operator on an IP address would be madness (plus my team wouldn&#8217;t be happy if coll eval came to a halt). Using the same function as above but slightly modified, we are able to get all of the IP subnets in a given range:</p>



<pre class="wp-block-code"><code><code>--Subnets in an IP Range<br>SELECT Distinct sub.IP_Subnets0 AS &#091;IP Subnet]<br>FROM v_RA_System_IPAddresses ipa<br>JOIN v_RA_System_IPSubnets sub on sub.ResourceID=ipa.ResourceID<br>WHERE<br>(&#091;dbo].fnGetNumericIPAddress(IP_Addresses0)<br>BETWEEN &#091;dbo].fnGetNumericIPAddress('192.168.5.1')<br>AND &#091;dbo].fnGetNumericIPAddress('192.168.7.255') )<br>AND<br>(&#091;dbo].fnGetNumericIPAddress(IP_Subnets0)<br>BETWEEN &#091;dbo].fnGetNumericIPAddress('192.168.5.1')<br>AND &#091;dbo].fnGetNumericIPAddress('192.168.7.255') )</code></code></pre>



<p class="wp-block-paragraph">Again, in my home lab this is not impressive, but it does return the only subnet that I have clients on (192.168.7.0). Hopefully you find this function useful the next time you need to deal with IP ranges and IP subnets.</p>



<p class="wp-block-paragraph">Originally posted on <a href="/">https://miketerrill.net/</a></p>
