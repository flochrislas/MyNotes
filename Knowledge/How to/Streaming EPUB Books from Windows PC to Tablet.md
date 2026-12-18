
Here's how to set up direct streaming of your EPUB collection from your Windows PC to your tablet over your home WiFi network without using cloud services.

## Option 1: Calibre + COPS Server (Most Complete Solution)

### Setup on Windows PC:
1. **Install Calibre**
   - Download and install Calibre from [calibre-ebook.com](https://calibre-ebook.com/)
   - Import your EPUB collection into Calibre's library

2. **Set up Calibre's Content Server**
   - Open Calibre
   - Click "Connect/Share" → "Start Content Server"
   - Note the IP address and port displayed (e.g., http://192.168.1.5:8080)
   - For permanent access: Go to Preferences → Sharing → Start server automatically when Calibre starts

3. **Configure Network Access**
   - Ensure your Windows firewall allows Calibre to communicate on your network
   - Keep your PC on whenever you want to access your books

### Access on Tablet:
1. **Android Option**
   - Install a compatible reader like Moon+ Reader Pro or PocketBook
   - In the app, look for "Network Library" or "OPDS Catalog" option
   - Add your Calibre server using the IP:port from above

2. **iPad Option**
   - Install apps like Marvin 3, KyBook, or Chunky Reader that support OPDS
   - Add your Calibre server as an OPDS catalog using the IP:port

## Option 2: Plex with Prologue/Chronicle Plugin (Simpler Setup)

### Setup on Windows PC:
1. **Install Plex Media Server**
   - Download from [plex.tv](https://www.plex.tv/media-server-downloads/)
   - Create a local account (no need to use cloud features)
   - Add your ebook folder as a library

2. **Install Chronicle Plugin**
   - Install the Chronicle or Prologue plugin for Plex
   - Configure it to recognize your EPUB files

### Access on Tablet:
1. **Install Plex App**
   - Get the Plex app on your Android or iPad
   - Connect to your local Plex server
   - Browse and stream your ebooks directly

## Option 3: Simple Network Sharing (Most Direct)

### Setup on Windows PC:
1. **Create a Shared Folder**
   - Right-click your ebooks folder → Properties → Sharing → Share
   - Set appropriate permissions
   - Note your computer's name or IP address

2. **Keep PC Awake**
   - Adjust power settings to prevent sleep mode when needed

### Access on Tablet:
1. **Android Option**
   - Install a file explorer app like Solid Explorer or ES File Explorer
   - Connect to network share via SMB using your PC's IP address
   - Open EPUB files with your preferred reader app

2. **iPad Option**
   - Use the Files app
   - Connect to server using "smb://your-pc-ip-address"
   - Browse and open files with Books app or another EPUB reader

## Recommended Apps for Reading

### Android:
- Moon+ Reader Pro
- PocketBook
- Librera Reader

### iPad:
- Marvin 3
- KyBook
- Chunky Reader

## Troubleshooting Tips

- Ensure both devices are on the same WiFi network
- Check Windows firewall settings if connection fails
- Use static IP for your PC to avoid changing addresses
- Test connectivity by accessing your PC's IP from your tablet's browser

The Calibre solution offers the most robust experience with library management and easy browsing, but the other options provide simpler setup if you prefer minimal configuration.

***
#media/book #media/software 