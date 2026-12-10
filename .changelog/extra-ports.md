### Fixed

- Expose the extra router ports of each project, such as a Vite dev server (`web_extra_exposed_ports`) and Mailpit, on their own stable ports. URLs with these ports are rewritten to the matching public port, instead of to `node:port:5173`
- Rewrite `text/javascript` responses, translate CORS origins, and pass WebSocket upgrades, so Vite modules and HMR work through the proxy
