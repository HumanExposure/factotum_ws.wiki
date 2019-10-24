To test out new features or deploy in `production`:

1. pull latest code
2. `docker build --no-cache . -t factotum-ws`
3. `docker run -p 8001:8001 factotum-ws`    