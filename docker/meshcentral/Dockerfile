# MeshCentral with the optional modules it would otherwise npm-install at first start.
# Doing that at BUILD time means the container runs as an unprivileged user with no write access to its code and
# no npm access at runtime, and the module versions are pinned here.
#
# The three modules below are exactly what MeshCentral asks for when OIDC sign-in is enabled (its startup log:
# "Installing modules [ 'passport@0.7.0', 'connect-flash@0.1.1', 'openid-client@5.7.1' ]"; unchanged in 1.3.3).
# When bumping MESH_TAG, start the new version once, read that line, and update the pins.
#
# NEVER run a version below 1.3.1: it fixed a flaw that was being used to take over MeshCentral servers and every
# computer connected to them (2026-10-23).
ARG MESH_TAG=1.3.3
FROM ghcr.io/ylianst/meshcentral:${MESH_TAG}-postgresql

RUN cd /opt/meshcentral/meshcentral \
 && npm install --no-audit --no-fund --no-optional --omit=optional \
      passport@0.7.0 connect-flash@0.1.1 openid-client@5.7.1 \
 && npm cache clean --force

# Since 1.3.0 the agent installers are not in the image: MeshCentral downloads them from GitHub when it starts. Fetch them
# here instead (each file is checked against the hash pinned in this release), so starting never depends on GitHub.
RUN cd /opt/meshcentral/meshcentral && node agents/check-releases.js --output /opt/meshcentral/meshcentral/agents
