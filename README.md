# 🚀 StreamVault-Cloud-Recorder

[![Open In Colab](https://img.shields.io/badge/Run_on_Colab-F9AB00?style=for-the-badge&logo=googlecolab&logoColor=white)](https://colab.research.google.com/github/lakshan-bandara/StreamVault-Cloud-Recorder/blob/main/Live_Stream_Recorder.ipynb)
[![WhatsApp Connect](https://img.shields.io/badge/Connect_on_WhatsApp-25D366?style=for-the-badge&logo=whatsapp&logoColor=white)](https://wa.me/94768855659)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue?style=for-the-badge)](file:///LICENSE)

**StreamVault** is a professional, cloud-powered live stream recording solution designed for **Google Colab**. Automatically capture live streams from **YouTube, Twitch, and more**, and sync them directly to your **Google Drive** in real-time.

![StreamVault Preview](assets/streamvault_preview.png)

## 💡 Why StreamVault?

In regions with data constraints or for users who can't keep their PC on 24/7, **StreamVault** provides a reliable background recording service. Once configured, it monitors your target stream and starts recording the moment it goes live—no manual intervention required.

## ✨ Key Features

- **✅ Auto-Record**: Automatically detects when a stream starts and begins capturing.
- **☁️ Cloud Sync**: Direct-to-Drive saving ensures you never lose a recording.
- **🎯 Professional UI**: Easy-to-use Colab Forms—no coding knowledge needed.
- **🔧 Powered by yt-dlp**: Supports 1000+ platforms with high-quality encoding.
- **🔄 Persistence**: Auto-restart logic keeps the recorder ready even if the stream drops.

## 🚀 How to Use

1. **Open the Notebook**: Click the "Open in Colab" badge in the project.
2. **Mount Drive**: Run Step 1 to link your Google Drive.
3. **Configure**: Enter the Stream URL and choose your preferred quality.
4. **Start**: Run Step 2 and let StreamVault handle the rest.

## 🛠️ Commands Used

The core engine uses:
```bash
yt-dlp --live-from-start --no-part -f "bestvideo+bestaudio/best" -o "/path/to/drive/%(title)s.%(ext)s" [URL]
```

---

## 👨‍💻 Developed By

**Lakshan**  
*Turning complex tools into simple solutions.*

### 📞 Contact Me
Got questions or need custom tools? Reach out via WhatsApp:

[![WhatsApp](https://img.shields.io/badge/WhatsApp-Contact-25D366?style=for-the-badge&logo=whatsapp&logoColor=white)](https://wa.me/94768855659)

---

## ⚖️ License

Distributed under the MIT License. See `LICENSE` for more information.
