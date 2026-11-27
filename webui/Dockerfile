FROM ghcr.io/open-webui/open-webui:v0.11.4
COPY assets/ /tmp/brand/
RUN for f in favicon.png favicon-96x96.png favicon-dark.png apple-touch-icon.png web-app-manifest-192x192.png web-app-manifest-512x512.png; do cp /tmp/brand/icon.png /app/build/static/$f; done \
 && for f in splash.png splash-dark.png; do cp /tmp/brand/logo.png /app/build/static/$f; done \
 && cp /tmp/brand/icon.png /app/backend/open_webui/static/favicon.png \
 && cp /tmp/brand/icon.png /app/backend/open_webui/static/logo.png \
 && cp /tmp/brand/logo.png /app/backend/open_webui/static/splash.png \
 && cp /tmp/brand/custom.css /app/build/static/custom.css \
 && cp /tmp/brand/custom.css /app/backend/open_webui/static/custom.css
ENV WEBUI_NAME="BPM Assistant"
