# Wistia Video Downloader Plus

A Safari web extension for iOS and macOS that enables downloading videos from Wistia.

## Features

- 🎥 Download videos from Wistia platform
- 🍎 Native Safari extension for macOS
- 📱 Compatible with iOS/iPadOS Safari
- 🔒 Privacy-focused with local processing
- ✨ Clean and intuitive user interface

## Platforms

- **macOS**: macOS 11.0 or later
- **iOS/iPadOS**: iOS 15.0 or later

## Installation

### macOS

1. Clone or download this repository
2. Open `Wistia Video Downloader Plus.xcodeproj` in Xcode
3. Select the macOS (App) scheme
4. Build and run the project (⌘+R)
5. Open Safari and go to **Safari** > **Settings** > **Extensions**
6. Enable "Wistia Video Downloader Plus"

### iOS/iPadOS

1. Clone or download this repository
2. Open `Wistia Video Downloader Plus.xcodeproj` in Xcode
3. Select the iOS (App) scheme
4. Build and run the project on your device (⌘+R)
5. On your device, go to **Settings** > **Safari** > **Extensions**
6. Enable "Wistia Video Downloader Plus"

## Development

### Project Structure

```
Wistia Video Downloader Plus/
├── iOS (App)/                  # iOS app wrapper
├── iOS (Extension)/            # iOS Safari extension
├── macOS (App)/               # macOS app wrapper
├── macOS (Extension)/         # macOS Safari extension
├── Shared (App)/              # Shared app code and resources
│   ├── ViewController.swift
│   └── Resources/
│       ├── Script.js
│       ├── Style.css
│       └── Main.html
└── Shared (Extension)/        # Shared extension code
    └── SafariWebExtensionHandler.swift
```

### Requirements

- Xcode 13.0 or later
- macOS 11.0+ for macOS development
- iOS 15.0+ for iOS development
- Valid Apple Developer account (for device testing)

### Building from Source

1. Clone the repository:
   ```bash
   git clone https://github.com/yourusername/wistia-video-downloader-plus.git
   cd wistia-video-downloader-plus
   ```

2. Open the project in Xcode:
   ```bash
   open "Wistia Video Downloader Plus.xcodeproj"
   ```

3. Update the bundle identifier in the project settings:
   - Currently set to: `com.yourCompany.Wistia-Video-Downloader-Plus`
   - Change to your own bundle identifier

4. Select your target platform (iOS or macOS) and build

## Usage

1. Navigate to any Wistia video page in Safari
2. The extension will automatically detect Wistia videos
3. Click the extension icon in Safari's toolbar
4. Follow the prompts to download the video

## Configuration

The extension can be managed through Safari's extension settings:

- **macOS**: Safari > Settings > Extensions > Wistia Video Downloader Plus
- **iOS**: Settings > Safari > Extensions > Wistia Video Downloader Plus

## Technical Details

- Built with Swift and Safari Extensions API
- Uses WKWebView for the extension interface
- Cross-platform shared codebase for iOS and macOS
- Native message passing between extension and host app

## Privacy

This extension:
- Processes all data locally on your device
- Does not collect or transmit any user data
- Does not track your browsing activity
- Only activates on Wistia video pages

## License

[Add your license here - e.g., MIT, GPL, etc.]

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

1. Fork the project
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## Support

If you encounter any issues or have questions:
- Open an issue on GitHub
- Check existing issues for solutions

## Disclaimer

This tool is for personal use only. Please respect copyright laws and the terms of service of Wistia and content creators. Only download videos you have permission to download.

## Author

Created by Rahul

---

**Note**: Remember to update the bundle identifier from `com.yourCompany.Wistia-Video-Downloader-Plus` to your own before building and distributing.
