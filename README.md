versi tanpa sudo, jadi semua instalasi & binary disimpan di dalam $HOME/.local/bin (tidak butuh akses root 👇):
```
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh -s -- -y && \
source $HOME/.cargo/env && \
apt update -y && \
apt install -y build-essential pkg-config libssl-dev protobuf-compiler git && \
git clone https://github.com/kira1752/nexus-cli.git && \
cd nexus-cli/clients/cli && \
cargo build --release && \
mkdir -p $HOME/.local/bin && \
cp target/release/nexus-network $HOME/.local/bin/nexus-network && \
chmod +x $HOME/.local/bin/nexus-network && \
echo 'export PATH=$PATH:$HOME/.local/bin' >> ~/.bashrc && \
source ~/.bashrc && \
echo "✅ Nexus Network CLI installed successfully! Run 'nexus-network --help' to verify."
```
Buat screen baru
```
screen -S nexus
```
Menjalankan node
```
nexus-network start --node-id YOURNODEID --max-threads 24 --max-difficulty extra_large_4
```
Menutup screen tanpa menghentikan node CTRL+A+D
