# Quick Installation Guide

## Install the Vela Language Support Extension

### Option 1: Command Line Installation (Recommended)

```bash
code --install-extension vela-language-support-0.0.1.vsix
```

### Option 2: Manual Installation via VS Code UI

1. Open Visual Studio Code
2. Press `Cmd+Shift+P` (macOS) or `Ctrl+Shift+P` (Windows/Linux)
3. Type: `Extensions: Install from VSIX...`
4. Navigate to and select: `vela-language-support-0.0.1.vsix`
5. Click "Install"
6. Restart VS Code when prompted

### Enable the Vela Icon Theme

After installation:

1. Press `Cmd+Shift+P` (macOS) or `Ctrl+Shift+P` (Windows/Linux)
2. Type: `Preferences: File Icon Theme`
3. Select: `Vela Icons`
4. The Vela icon will now appear for all `.vela` files

### Test the Extension

1. Create a new file: `test.vela`
2. Add some Vela code (see example below)
3. Verify:
   - ✅ File shows Vela icon
   - ✅ Language mode shows "Vela" (bottom right)
   - ✅ Syntax highlighting works
   - ✅ Auto-closing brackets work
   - ✅ Comments are highlighted

### Example Vela Code

```vela
// Welcome to Vela!
site myWebsite {
    page home {
        hero {
            button "Get Started"
        }
        
        section {
            card {
                var title = "Hello World"
                state isActive = true
            }
        }
        
        footer {
            theme "dark"
        }
    }
}

function calculate(x, y) {
    if (x > 0) {
        for (let i = 0; i < y; i++) {
            return x + y
        }
    } else {
        return 0
    }
}

class MyComponent {
    component content {
        state counter = 42
    }
}
```

### Troubleshooting

**Extension not working?**
- Make sure you restarted VS Code after installation
- Check that the file has `.vela` extension
- Verify the extension is enabled in Extensions view

**Icon not showing?**
- Enable the "Vela Icons" theme (see instructions above)
- Restart VS Code

**Need help?**
- Check the README.md file for detailed documentation
- Review the SUMMARY.md file for complete feature list
