from alpine:3.23.3

copy plugin.yaml /home/argocd/cmp-server/config/plugin.yaml

# renovate: datasource=github-releases depName=pkl packageName=apple/pkl
env PKL_VERSION=0.32.1

# Decrypts sealed `*.pkl.sops` components (see plugin.yaml); GCP KMS creds come from the pod.
# renovate: datasource=github-releases depName=sops packageName=getsops/sops
env SOPS_VERSION=v3.13.3

run <<-EOF
    set -e
    apk add --no-cache curl gcompat
    curl -L -o pkl "https://github.com/apple/pkl/releases/download/${PKL_VERSION}/pkl-linux-amd64"
    chmod +x pkl
    mv pkl /usr/local/bin/
    curl -fsSLO "https://github.com/getsops/sops/releases/download/${SOPS_VERSION}/sops-${SOPS_VERSION}.linux.amd64"
    curl -fsSLO "https://github.com/getsops/sops/releases/download/${SOPS_VERSION}/sops-${SOPS_VERSION}.checksums.txt"
    grep " sops-${SOPS_VERSION}.linux.amd64\$" "sops-${SOPS_VERSION}.checksums.txt" | sha256sum -c -
    install -m 0755 "sops-${SOPS_VERSION}.linux.amd64" /usr/local/bin/sops
    rm "sops-${SOPS_VERSION}.linux.amd64" "sops-${SOPS_VERSION}.checksums.txt"
    apk del --no-cache curl
    rm -rf /var/log/apk.log /lib/apk/db/
EOF

run pkl --version && sops --version

entrypoint ["/var/run/argocd/argocd-cmp-server"]