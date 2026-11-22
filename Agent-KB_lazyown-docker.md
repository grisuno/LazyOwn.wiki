# Subsystem: lazyown-docker

## lazyown-docker/entrypoint.sh
- Doc: LazyOwn Entrypoint Script Initializes LazyOwn framework in a Docker container with tmux sessions
- Layer: utility
- Language: sh

## lazyown-docker/hostdiscover.sh
- Layer: utility
- Language: sh
- Symbols:
  - `extract_ips_from_arp` (function, line 21)
  - `extract_listening_ips_from_netstat` (function, line 26)

## lazyown-docker/init.sh
- Layer: utility
- Language: sh
- Imported by: [`2026-11-22_020411/jquery-1.11.3.min.js`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/2026-11-22_020411/jquery-1.11.3.min.js), [`static/js/3d-force-graph-1.73.4.min.js`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/static/js/3d-force-graph-1.73.4.min.js), [`static/js/chart.min.js`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/static/js/chart.min.js), [`static/js/html2pdf.bundle.min.js`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/static/js/html2pdf.bundle.min.js), [`static/js/jquery-3.5.1.slim.min.js`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/static/js/jquery-3.5.1.slim.min.js), [`static/js/particles.js`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/static/js/particles.js), [`static/js/quill-2.0.3.js`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/static/js/quill-2.0.3.js), [`static/js/vis-network-9.1.2.min.js`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/static/js/vis-network-9.1.2.min.js), [`static/js/vis-network.min.js`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/static/js/vis-network.min.js), [`static/js/xterm.js`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/static/js/xterm.js)

## lazyown-docker/mkdocker.sh
- Doc: LazyOwn Dockerizer Script Builds, runs, and manages Docker containers for LazyOwn red teaming...
- Layer: utility
- Language: sh
- Symbols:
  - `usage` (function, line 23)
  - `log` (function, line 36)
  - `check_docker` (function, line 41)
  - `check_file` (function, line 49)
  - `container_exists` (function, line 58)
  - `image_exists` (function, line 63)
  - `get_ports` (function, line 68)
  - `build_image` (function, line 93)
  - `validate_payload` (function, line 109)
  - `run_container` (function, line 117)
  - `stop_container` (function, line 187)
  - `clean_container_and_image` (function, line 197)
