⚠️ DweebUI is management interface with a high level of access, and should not be directly exposed to the internet. ⚠️

External access should be done through VPN or SSH (with key exchange).

A reverse proxy is required to ensure you have a secure connection and that passwords aren't being transmitted in plaintext. As shown with the lock icon:

![secure](https://github.com/lllllllillllllillll/DweebUI/assets/147879489/35f8a4ff-3487-43fa-8095-a5167ff7b120)

(Recommended: Nginx Proxy Manager)

If you choose to expose DweebUI to the internet, please ensure you've set a very long registration secret, and that you monitor Syslogs for failed sign-in attempts.

See also: [Should you expose Portainer (or Agent) to the Internet??](https://www.portainer.io/blog/should-you-expose-portainer-or-agent-to-the-internet)
