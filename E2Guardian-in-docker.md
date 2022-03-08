https://hub.docker.com/r/beechfuzz/e2guardian

docker run -d --name="e2guardian" \
    -v /path/to/config:/config \
    -v /path/to/log:/app/log \
    -p 8080:8080 \
    -e PUID=#### \
    -e PGID=#### \
    --restart=unless-stopped \
    beechfuzz/e2guardian

docker run -d --name="e2guardian"     -v ./e2g/config:/etc/e2guardian     -v ./e2g/log:/var/log     -p 8080:8080     --restart=unless-stopped      beechfuzz/e2guardian