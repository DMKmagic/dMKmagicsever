minecraft-crossplay-server/
├── .github/
│   └── workflows/
│       └── server.yml          # GitHub Actions tự động chạy server
├── scripts/
│   ├── download-plugins.sh     # Tải Geyser + Floodgate
│   ├── start-server.sh         # Script khởi động server
│   └── update-plugins.sh       # Cập nhật plugin tự động
├── config/
│   ├── server.properties       # Cấu hình server
│   └── geyser-config.yml       # Cấu hình Geyser
├── docker-compose.yml          # Chạy bằng Docker (tùy chọn)
├── Dockerfile
├── README.md
└── .gitignore
