sudo tee /etc/docker/daemon.json <<-'EOF'
{ "insecure-registries": ["172.30.0.0/16"] }
EOF

