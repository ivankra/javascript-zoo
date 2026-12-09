ARG BASE=jsz-node
FROM $BASE

# Same toolchain as Ant's release builds (Dockerfile.glibc in the Ant repo):
# Node LTS, clang/lld from apt.llvm.org and a pinned meson. Rust is not needed
# here, the build fetches its own pinned toolchain into .cache/rust.
ARG NODE_VERSION=22
ARG LLVM_VERSION=21
ARG LLVM_FINGERPRINT=6084F3CF814B57C1CF12EFD515CF4D18AF4F7421
ARG MESON_VERSION=1.12.1
ARG MESON_SHA256=930bc7542cbd9f57009e182fd014eba48cf1a0180a7b9006d2d32d8f168d8b02

# jsz-node tracks the newest Node, whose npm no longer reads npm-shrinkwrap.json
RUN <<EOF
#!/bin/bash
set -e
source /opt/nvm/nvm.sh
nvm install "$NODE_VERSION"
ln -s "$(dirname "$(dirname "$(nvm which "$NODE_VERSION")")")" /opt/node-lts
EOF

RUN <<EOF
set -eux
apt-get update -y
apt-get install -y --no-install-recommends gpg gpgv
curl -fsSL https://apt.llvm.org/llvm-snapshot.gpg.key -o /tmp/llvm.asc
gpg --show-keys --with-colons /tmp/llvm.asc \
  | awk -F: '$1 == "fpr" { print $10 }'     \
  | grep -qx "$LLVM_FINGERPRINT"
gpg --dearmor -o /usr/share/keyrings/llvm.gpg /tmp/llvm.asc
rm -f /tmp/llvm.asc
codename=$(lsb_release -sc)
cat <<LIST >/etc/apt/sources.list.d/llvm.list
deb [signed-by=/usr/share/keyrings/llvm.gpg] https://apt.llvm.org/$codename/ llvm-toolchain-$codename-$LLVM_VERSION main
LIST
apt-get update -y
apt-get install -y --no-install-recommends \
  clang-$LLVM_VERSION                      \
  lld-$LLVM_VERSION                        \
  llvm-$LLVM_VERSION
ln -s clang /usr/lib/llvm-$LLVM_VERSION/bin/cc
ln -s clang++ /usr/lib/llvm-$LLVM_VERSION/bin/c++
EOF

RUN <<EOF
set -eux
echo "meson==$MESON_VERSION --hash=sha256:$MESON_SHA256" >/tmp/meson.txt
python3 -m venv /opt/meson
/opt/meson/bin/pip install --no-cache-dir --require-hashes -r /tmp/meson.txt
ln -s /opt/meson/bin/meson /usr/local/bin/meson
EOF

ENV PATH=/opt/node-lts/bin:/usr/lib/llvm-$LLVM_VERSION/bin:$PATH
ENV CC=clang CXX=clang++ CC_LD=lld CXX_LD=lld AR=llvm-ar RANLIB=llvm-ranlib CMAKE_AR=llvm-ar CMAKE_RANLIB=llvm-ranlib

# For dist.py - copied into "cc" field in binary's metadata json
RUN clang -v 2>&1 | sed -ne 's/.*clang version /clang /p' >/jsz_cc

WORKDIR /src
ARG REPO=https://github.com/theMackabu/ant.git
RUN git clone --depth=1 "$REPO" .

ARG REV=master
RUN git fetch --depth=1 origin "$REV" && git checkout FETCH_HEAD && git rev-parse HEAD

# Dependencies are meson wraps fetched from several hosts, retry on a flaky network
RUN <<EOF
set -eu
for delay in 0 15 30 60 120; do
  sleep "$delay"
  if meson subprojects download; then exit 0; fi
done
exit 1
EOF

RUN <<EOF
set -eux
meson setup build -Dbuild_timestamp="$(git log -1 --format=%ct)"
meson compile -C build
EOF

COPY build/dist.py ./
RUN ./dist.py /dist/ant --binary=/src/build/ant version="$(/src/build/ant --version-raw)"
