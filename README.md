🔐 Web Application Penetration Test — Lab Environment

Fullstendig sikkerhetsrevisjon av en simulert e-handelsapplikasjon, gjennomført som avsluttende eksamensprosjekt i Etisk hacking. Testen følger OWASP Top 10 Testing Guide og en strukturert fire-fase pentest-metodikk.

📌 Karakter: A – Eksamen ble vurdert til toppkarakter i faget [fagkode] – Etisk hacking og penetrasjonstesting ved Høyskolen Kristiania.

---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

📄 Innhold


Metodikk
- OWASP Top 10 Testing Guide
- Fire faser: planlegging → utforskning → angrep → rapportering
- Verktøy: Nmap, sqlmap, Wireshark, OWASP ZAP, Hashcat, BeEF, ssh-audit


Omfang
- Whitebox-test mot et bevisst sårbart lab-miljø
- Webapplikasjon og underliggende infrastruktur


Funn
- 15 kritiske sårbarheter, inkludert SQL Injection og root-tilgang via passordgjenbruk
- Flere høy-risiko funn: XSS, IDOR, svak TLS/SSH-konfigurasjon
- Medium/lav risiko: manglende CSRF-beskyttelse, HTTP security headers

Konsekvenser
- Full tilgang til database og kundedata
- Overtakelse av brukerkontoer
- Vei til full systemkompromittering demonstrert


Anbefalte tiltak
- Prepared statements og streng input-validering
- Sterk passordhashing (bcrypt/Argon2)
- HTTP security headers og CSRF-tokens
- Strengere tilgangskontroll og autentisering

- -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------


🛠️ Ferdigheter demonstrert
- SQL Injection
- Nmap / SSLyze
- Burp Suite
- XSS
- MITM/ARP
- Spoofing
- Privilege Escalation
- OWASP ZAP
- sqlmap
-  Nettverksanalyse
-  Rapportskriving
---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

🎓 Læringsutbytte
- Hvordan flere lavgradige funn kan kjedes sammen til full systemkompromittering
- Praktisk bruk av bransjeverktøy for rekognosering, utnyttelse og validering
- Å skrive sikkerhetsfunn som er forståelige for både tekniske team og ledelse

---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
📜 Lisens
- Dette prosjektet er laget som en del av eksamen i ETH2100 – Etisk hacking og penetrasjonstesting ved Høyskolen Kristiania.
Rapporten er kun til bruk i lærings- og demonstrasjonsøyemed.
