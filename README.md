# 🎵 Mufft Ganna Bajaooo - Music Player

A Spotify-like music player web application that streams songs from YouTube.

## ✨ Features

### 🔍 Search & Play
- Search for any song on YouTube
- Stream songs directly without downloading
- Real-time search with debouncing

### 📋 Playlists
- Create custom playlists with any name
- Add songs to multiple playlists
- Play entire playlists
- Delete songs or entire playlists
- View all your playlists in the sidebar

### 🎶 Queue System
- Add songs to queue to play them in order
- View queue in right sidebar
- Jump to any song in queue
- Remove songs from queue
- Shuffle queue
- Clear entire queue
- Queue persists on page refresh

### ❤️ Favorites/Likes
- Like/unlike any song with the heart icon
- Liked songs are saved
- Heart icon changes color (green when liked)

### ⏯️ Player Controls
- Play/Pause
- Next/Previous (navigates queue)
- Progress bar with seek
- Volume control
- Current time and duration display
- Now playing information

### 💾 Data Storage
- All data saved to **browser localStorage**
- Playlists persist across sessions
- Queue saved (optional auto-restore)
- Favorites are permanent
- No login required

### 📱 Responsive Design
- Works on desktop and mobile
- Dark theme (Spotify-like)
- Sidebar hides on smaller screens
- Touch-friendly controls

### 🔌 PWA Support
- Service Worker for offline caching
- Can be installed as app
- Works on mobile devices

## 🚀 Setup & Installation

### Requirements
- Python 3.7+
- pip (Python package manager)

### Step 1: Install Dependencies

```bash
pip install -r requirements.txt
```

### Step 2: Run the App

```bash
python app.py
```

The app will start on `http://localhost:5000`

### Step 3: Open in Browser

Visit `http://localhost:5000` in your web browser

## 📦 Dependencies

| Package | Version | Purpose |
|---------|---------|---------|
| Flask | 2.3.3 | Web framework |
| yt-dlp | 2023.7.6 | YouTube streaming |
| Werkzeug | 2.3.7 | Flask utilities |
| gunicorn | 21.2.0 | Production server |

## 🎮 How to Use

### Search for Songs
1. Type in the search box at the top
2. Results appear automatically
3. Click the play button to play a song

### Create a Playlist
1. Click the `+` icon in "Your Library" (left sidebar)
2. Enter a playlist name
3. Click "Create"
4. Playlist appears in your library

### Add Songs to Playlist
1. Search for a song
2. Click the **folder icon (📁)** button
3. Select your playlist from the modal
4. Song is added!

### Add to Queue
1. Click the **plus button (➕)** on any song
2. Song appears in the right sidebar queue
3. Songs play in queue order

### Like a Song
1. Click the **heart icon (❤️)** on any song
2. Heart turns green when liked
3. Liked songs are saved

### Play a Playlist
1. Click a playlist name in the sidebar
2. Click "Play All" button
3. All songs in the playlist will play

## 🎵 Player Controls

| Control | Action |
|---------|--------|
| **▶️ Play** | Starts playback |
| **⏸️ Pause** | Pauses current song |
| **⏭️ Next** | Plays next song in queue |
| **⏮️ Previous** | Plays previous song in queue |
| **🔀 Shuffle** | Randomizes queue order |
| **Progress Bar** | Click to seek to position |

## 📁 Project Structure

```
Mufft Ganna Bajaooo/
├── app.py                    # Flask backend
├── requirements.txt          # Python dependencies
├── render.yaml              # Deployment config
├── gunicorn.conf.py         # Gunicorn settings
├── README.md                # This file
├── templates/
│   └── index.html           # Frontend + all JS
├── static/
│   ├── manifest.json        # PWA manifest
│   ├── service-worker.js    # Offline support
│   └── icons/               # App icons
└── yt-dlp                   # YouTube downloader
```

## 🌐 Deployment

### Deploy on Render

1. Push code to GitHub
2. Connect GitHub repo to Render
3. Create new Web Service
4. Set build command: `pip install -r requirements.txt`
5. Set start command: `gunicorn app:app`
6. Deploy!

The app will be available at your Render domain.

### Deploy on Heroku

```bash
heroku create your-app-name
git push heroku main
heroku open
```

### Deploy Locally

Simply run `python app.py` and access at `http://localhost:5000`

## 🔧 Configuration

### Change Port
Set the `PORT` environment variable:
```bash
export PORT=8000
python app.py
```

### Search Results
Change the number of results (currently 5):
Edit `app.py` line 41: `f"ytsearch5:{query}"` → Change 5 to desired number

### Debug Mode
Set in `app.py` line 123:
```python
app.run(host='0.0.0.0', port=port, debug=True)
```

## ⚠️ Important Notes

### Data Storage
- All data stored in **browser localStorage**
- Data lost if browser cache is cleared
- Data not synced across devices
- Each browser/device has separate data

### YouTube Restrictions
- Some regions may have YouTube access restrictions
- VPN or proxy may be needed in restricted areas
- Geo-bypass is enabled by default

### Performance
- Search returns 5 results (can be increased)
- Works best with good internet connection
- No download/storage limit (streams only)

## 🐛 Troubleshooting

### App Won't Start
```bash
# Check if port 5000 is in use
lsof -i :5000

# Kill process on port 5000
kill -9 <PID>

# Try different port
export PORT=8000
python app.py
```

### Search Returns No Results
- Check internet connection
- Try a different search term
- YouTube service might be temporarily down

### Songs Won't Play
- Check internet connection
- Try refreshing the page
- Try a different song
- Check browser console (F12) for errors

### Data Lost After Refresh
- localStorage was cleared
- Try recreating playlists
- Check browser settings for storage

## 📝 License

This project uses `yt-dlp` which is licensed under Unlicense.

## 🤝 Contributing

Feel free to fork and modify!

## 📞 Support

For issues or questions:
1. Check this README
2. Check browser console (F12) for errors
3. Try a different browser
4. Restart the app

---

**Happy listening! 🎵**
