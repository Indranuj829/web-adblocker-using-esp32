# The explanation of the code: how this ESP32 microcontroller blocks ads

![Description](https://raw.githubusercontent.com/Indranuj829/web-adblocker-using-esp32/main/img1)

## The core embedded C libraries used for this:
### Basically the project uses an esp32 devkit V1 + a oled screen to give an small tiny os interface.
### So FS.h is the core file system wrapper library built into the ESP32 ,Arduino core, providing a unified API to manage files and directories across different storage media.
### LittleFS.h is the smaller version of FS.h actually built for exp32,arduino uno etc...In code both are used for convenience.
### WiFi.h:The WiFi.h library in the ESP32 Arduino core provides built-in 802.11b/g/n Wi-Fi capabilities for ESP32 microcontrollers without needing an external Wi-Fi shield.
### WebServer.h:In this project the esp32 acts as a server or a middle men (filter) so this library is used to configure esp32 to a server.
### WiFiUdp.h:Is a built-in header file in the ESP32 Arduino Core that lets your ESP32 send and receive User Datagram Protocol (UDP) packets over Wi-Fi without needing to install any external libraries.More detailed info about this given in end of this readme file.
## The core embedded C code (a section in the full code that does website filtering) for the ad blocker (DNS filter):
### const char* WIFI_SSID = "vivo 1907";
### const char* WIFI_PASSWORD = "HAIVIVO1";

### WebServer webServer(80);
### bool webServerStarted = false;
### WiFiUDP dnsUdp;       // listens for client DNS requests on UDP/53
### WiFiUDP upstreamUdp;  // sends ordinary DNS requests to public resolver
### bool dnsServerStarted = false;
### int webSelection = 0;
### unsigned long websitesSent = 0;
### unsigned long dnsQueries = 0;
### unsigned long dnsBlocked = 0;
### unsigned long dnsForwarded = 0;
### unsigned long dnsErrors = 0;
### String pendingWebsiteName = "None yet";
### String pendingWebsiteURL = "";

### // Small starter blocklist. You can add domains here; suffix matching also
### // blocks subdomains, e.g. pagead.example.com when example.com is listed.
### const char* blockedDomains[] = {
 ### "doubleclick.net", "googlesyndication.com", "googleadservices.com",
  ### "adservice.google.com", "pagead2.googlesyndication.com",
   ### "adnxs.com", "adsrvr.org", "taboola.com", "outbrain.com",
  ### "criteo.com", "casalemedia.com", "adform.net", "advertising.com",
  ### "adroll.com", "serving-sys.com", "zedo.com", "popads.net",
  ### "propellerads.com", "adcolony.com", "applovin.com", "unityads.unity3d.com",
  ### "scorecardresearch.com", "analytics.yahoo.com"
### };
### const size_t BLOCKED_DOMAIN_COUNT = sizeof(blockedDomains) / sizeof(blockedDomains[0]);

### const int WEB_SITE_COUNT = 4;
### const char* webSiteNames[WEB_SITE_COUNT] = {
 ### "Wikipedia", "DuckDuckGo", "GitHub", "Example.com"
### };
### const char* webSiteURLs[WEB_SITE_COUNT] = {
 ### "https://www.wikipedia.org/",
  ### "https://duckduckgo.com/",
  ### "https://github.com/",
  ### "https://example.com/"
### };
### // ---------------- WEB ADBLOCK APP + DNS FILTER ----------------

String jsonEscape(const String& input) {
  String out;
  for (size_t i = 0; i < input.length(); i++) {
    char c = input[i];
    if (c == '"' || c == '\\') out += '\\';
    if (c == '\n' || c == '\r') continue;
    out += c;
  }
  return out;
}

bool isBlockedDomain(const String& domain) {
  String d = domain;
  d.toLowerCase();
  while (d.endsWith(".")) d.remove(d.length() - 1);
  for (size_t i = 0; i < BLOCKED_DOMAIN_COUNT; i++) {
    String blocked = blockedDomains[i];
    blocked.toLowerCase();
    if (d == blocked || (d.length() > blocked.length() &&
        d.endsWith("." + blocked))) return true;
  }
  return false;
}

// Decode the question's uncompressed QNAME. Returns the offset of its zero byte.
int decodeDnsQuestionName(const uint8_t* packet, int length, String& domain) {
  int pos = 12;
  domain = "";
  while (pos < length) {
    uint8_t labelLength = packet[pos];
    if (labelLength == 0) return pos;
    // A query QNAME should not contain compression pointers.
    if ((labelLength & 0xC0) != 0 || labelLength > 63 || pos + 1 + labelLength >= length)
      return -1;
    if (domain.length()) domain += ".";
    for (int i = 0; i < labelLength; i++) {
      char c = (char)packet[pos + 1 + i];
      domain += c;
    }
    pos += 1 + labelLength;
    if (domain.length() > 253) return -1;
  }
  return -1;
}

void sendDnsPacket(const IPAddress& clientIP, uint16_t clientPort,
                   const uint8_t* packet, size_t length) {
  dnsUdp.beginPacket(clientIP, clientPort);
  dnsUdp.write(packet, length);
  dnsUdp.endPacket();
}

void answerBlockedDns(const uint8_t* query, int queryLength, int qnameEnd,
                      uint16_t qtype, const IPAddress& clientIP, uint16_t clientPort) {
  uint8_t response[512];
  int questionLength = qnameEnd + 1 + 4 - 12;
  int responseLength = 12 + questionLength;
  if (responseLength > queryLength || responseLength > (int)sizeof(response)) return;
  memcpy(response, query, responseLength);
  // QR=1, RD copied, RA=1, RCODE=NOERROR.
  response[2] = 0x81;
  response[3] = 0x80;
  response[4] = 0; response[5] = 1; // QDCOUNT
  response[6] = 0; response[7] = (qtype == 1) ? 1 : 0; // A gets 0.0.0.0
  response[8] = 0; response[9] = 0;
  response[10] = 0; response[11] = 0;
  if (qtype == 1) {
    const uint8_t answer[] = {
      0xC0, 0x0C,             // name pointer to QNAME
      0x00, 0x01,             // TYPE A
      0x00, 0x01,             // CLASS IN
      0x00, 0x00, 0x00, 0x3C, // TTL 60 seconds
      0x00, 0x04,             // RDLENGTH
      0x00, 0x00, 0x00, 0x00  // 0.0.0.0
    };
    memcpy(response + responseLength, answer, sizeof(answer));
    responseLength += sizeof(answer);
  }
  sendDnsPacket(clientIP, clientPort, response, responseLength);
}

void answerDnsServFail(const uint8_t* query, int queryLength, int qnameEnd,
                       const IPAddress& clientIP, uint16_t clientPort) {
  uint8_t response[512];
  int responseLength = qnameEnd + 1 + 4;
  if (responseLength > queryLength || responseLength > (int)sizeof(response)) return;
  memcpy(response, query, responseLength);
  response[2] = 0x81;
  response[3] = 0x82; // SERVFAIL
  response[6] = 0; response[7] = 0;
  response[8] = 0; response[9] = 0;
  response[10] = 0; response[11] = 0;
  sendDnsPacket(clientIP, clientPort, response, responseLength);
}

void processDnsQueries() {
  if (!dnsServerStarted) return;
  int packetSize = dnsUdp.parsePacket();
  if (packetSize <= 0) return;

  IPAddress clientIP = dnsUdp.remoteIP();
  uint16_t clientPort = dnsUdp.remotePort();
  uint8_t query[512];
  int len = dnsUdp.read(query, min(packetSize, (int)sizeof(query)));
  if (len < 17) { dnsErrors++; return; }
  dnsQueries++;

  String domain;
  int qnameEnd = decodeDnsQuestionName(query, len, domain);
  if (qnameEnd < 0 || qnameEnd + 4 >= len) {
    dnsErrors++;
    return;
  }
  int qtypePos = qnameEnd + 1;
  uint16_t qtype = ((uint16_t)query[qtypePos] << 8) | query[qtypePos + 1];

  if (isBlockedDomain(domain)) {
    dnsBlocked++;
    answerBlockedDns(query, len, qnameEnd, qtype, clientIP, clientPort);
    return;
  }

  // Forward unblocked queries to Cloudflare DNS. This starter proxy handles
  // one query at a time to keep the implementation small for the ESP32.
  upstreamUdp.flush();
  if (!upstreamUdp.beginPacket(IPAddress(1, 1, 1, 1), 53) ||
      upstreamUdp.write(query, len) != (size_t)len || !upstreamUdp.endPacket()) {
    dnsErrors++;
    answerDnsServFail(query, len, qnameEnd, clientIP, clientPort);
    return;
  }

  unsigned long started = millis();
  while (millis() - started < 1300) {
    int replySize = upstreamUdp.parsePacket();
    if (replySize > 0) {
      uint8_t reply[512];
      int replyLen = upstreamUdp.read(reply, min(replySize, (int)sizeof(reply)));
      if (replyLen >= 12 && reply[0] == query[0] && reply[1] == query[1]) {
        dnsForwarded++;
        sendDnsPacket(clientIP, clientPort, reply, replyLen);
        return;
      }
    }
    delay(1);
  }
  dnsErrors++;
  answerDnsServFail(query, len, qnameEnd, clientIP, clientPort);
}

void handleWebRoot() {
  String html = R"HTML(<!doctype html><html><head><meta name="viewport" content="width=device-width,initial-scale=1"><title>PocketOS DNS AdBlock</title><style>
  body{font-family:system-ui,Arial;margin:0;background:#101827;color:#f3f6fb;padding:18px}main{max-width:560px;margin:auto}section{background:#1b2739;border-radius:16px;padding:16px;margin:12px 0}h1{font-size:24px;margin:4px 0}p{line-height:1.45;color:#c9d4e5}.pill{display:inline-block;padding:5px 10px;border-radius:20px;background:#263e35;color:#a9f0c1}a.open{display:block;width:100%;box-sizing:border-box;border:0;border-radius:10px;padding:13px;margin-top:10px;background:#d8e7ff;color:#13213a;font-size:16px;font-weight:700;text-align:center;text-decoration:none}small{color:#aebbd0}.url{overflow-wrap:anywhere;font-size:13px;color:#aebbd0}
  </style></head><body><main><h1>🛡️ PocketOS DNS AdBlock</h1><p>The ESP32 filters DNS requests for devices that explicitly use its IP as their DNS server.</p><section><b>ESP32 connection</b><p id="wifi">Checking…</p><b>DNS filtering statistics</b><p id="stats">Waiting for DNS requests…</p><small>Blocked DNS requests are answered with 0.0.0.0 for A records (or no address for other record types). This is a small starter blocklist, not a complete Pi-hole replacement.</small></section><section><b>Latest website selected on PocketOS</b><p id="site">No website sent yet</p><div class="url" id="url"></div><a id="open" class="open" href="#" target="_blank" rel="noopener" style="display:none">Open selected website</a><small>Open this dashboard on the phone and tap the link when it appears.</small></section><section><b>Use this ESP32 as DNS</b><p>On a client connected to the same Wi-Fi network, edit its Wi-Fi settings and set DNS 1 to the ESP32 IP shown above. Turn Android Private DNS off while testing; encrypted DNS can bypass this filter.</p><p><b>Important:</b> the phone that creates a hotspot generally cannot use that same hotspot as a client. To filter that phone, connect both the ESP32 and phone to a separate router or another phone's hotspot, and ensure clients can reach each other.</p></section><section><b>Quick links</b><div id="links"></div></section></main><script>
  let lastStamp=-1;let known=[['Wikipedia','https://www.wikipedia.org/'],['DuckDuckGo','https://duckduckgo.com/'],['GitHub','https://github.com/'],['Example.com','https://example.com/']];const links=document.getElementById('links');known.forEach(x=>{let a=document.createElement('a');a.href=x[1];a.target='_blank';a.rel='noopener';a.className='open';a.textContent='Open '+x[0];links.appendChild(a)});
  async function update(){try{let r=await fetch('/status',{cache:'no-store'});let d=await r.json();document.getElementById('wifi').textContent=d.connected?'Connected · ESP32 IP '+d.ip:'Not connected to Wi-Fi';document.getElementById('stats').textContent='Queries: '+d.queries+' · Blocked: '+d.blocked+' · Forwarded: '+d.forwarded+' · Errors: '+d.errors+' · Links sent: '+d.sent;if(d.stamp!==lastStamp){lastStamp=d.stamp;document.getElementById('site').textContent=d.name;document.getElementById('url').textContent=d.url;let a=document.getElementById('open');if(d.url){a.href=d.url;a.style.display='block'}else{a.style.display='none'}}}catch(e){document.getElementById('wifi').textContent='Cannot reach ESP32. Check Wi-Fi/IP.'}}
  update();setInterval(update,1200);
  </script></body></html>)HTML";
  webServer.send(200, "text/html; charset=utf-8", html);
}

void handleWebStatus() {
  String json = "{";
  json += "\"connected\":" + String(WiFi.status() == WL_CONNECTED ? "true" : "false");
  json += ",\"ip\":\"" + WiFi.localIP().toString() + "\"";
  json += ",\"name\":\"" + jsonEscape(pendingWebsiteName) + "\"";
  json += ",\"url\":\"" + jsonEscape(pendingWebsiteURL) + "\"";
  json += ",\"sent\":" + String(websitesSent);
  json += ",\"queries\":" + String(dnsQueries);
  json += ",\"blocked\":" + String(dnsBlocked);
  json += ",\"forwarded\":" + String(dnsForwarded);
  json += ",\"errors\":" + String(dnsErrors);
  json += ",\"stamp\":" + String(websitesSent);
  json += "}";
  webServer.sendHeader("Cache-Control", "no-store");
  webServer.send(200, "application/json", json);
}

void startWebServerIfConnected() {
  if (WiFi.status() == WL_CONNECTED && !webServerStarted) {
    webServer.on("/", HTTP_GET, handleWebRoot);
    webServer.on("/status", HTTP_GET, handleWebStatus);
    webServer.begin();
    webServerStarted = true;
    Serial.println("PocketOS web dashboard started.");
    Serial.print("Open dashboard: http://");
    Serial.println(WiFi.localIP());
  }
  if (WiFi.status() == WL_CONNECTED && !dnsServerStarted) {
    if (dnsUdp.begin(53) && upstreamUdp.begin(53000)) {
      dnsServerStarted = true;
      Serial.println("DNS blocker listening on UDP port 53.");
      Serial.println("Configure client DNS to the ESP32 IP shown below.");
      Serial.print("DNS server IP: ");
      Serial.println(WiFi.localIP());
    } else {
      Serial.println("Could not start DNS sockets.");
    }
  }
}



