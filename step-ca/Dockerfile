FROM smallstep/step-ca:0.31.0@sha256:40a24695771024b747e556e82527c5a3e1a8064d5b0f88814a2b008d5f4b5d7b

# Upstream applies cap_net_bind_service to step-ca. This stack listens on 9000,
# and a file capability cannot be executed together with no-new-privileges and
# cap_drop: ALL. A plain copy preserves the binary but drops the unneeded xattr.
USER root
RUN cp /usr/local/bin/step-ca /usr/local/bin/step-ca.unprivileged \
    && mv -f /usr/local/bin/step-ca.unprivileged /usr/local/bin/step-ca \
    && chmod 0755 /usr/local/bin/step-ca

USER 1000:1000
