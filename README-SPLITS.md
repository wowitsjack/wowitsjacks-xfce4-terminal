# XFCE4 Terminal with Split Terminal Support

A fork of XFCE4 Terminal with added split terminal functionality, similar to tmux or Terminator.

## Features

### Split Terminal Support
- **Vertical Split**: `Ctrl+Shift+E` - Split current terminal vertically (side by side)
- **Horizontal Split**: `Ctrl+Shift+O` - Split current terminal horizontally (top and bottom)
- **Close Split**: `Ctrl+Shift+W` - Close the currently focused split

### Smart Split Management
- Click on any split to focus it before creating a new split
- Splits properly collapse when closed, returning to single terminal view
- Terminals automatically resize to fill available space
- Splits work seamlessly with tabs - each tab can have its own split layout
- Proper cleanup when exiting shells (`exit` command or Ctrl+D)

## Installation

### From Source

#### Prerequisites
```bash
sudo apt-get install build-essential meson ninja-build libgtk-3-dev libvte-2.91-dev \
                     libxfce4ui-2-dev xfce4-dev-tools libpcre2-dev
```

#### Build and Install
```bash
git clone https://github.com/wowitsjack/wowitsjacks-xfce4-terminal.git
cd wowitsjacks-xfce4-terminal
meson setup build
cd build
ninja
sudo ninja install
```

The binary will be installed to `/usr/local/bin/xfce4-terminal`.

## Usage

1. Launch xfce4-terminal
2. Press `Ctrl+Shift+E` to split vertically or `Ctrl+Shift+O` to split horizontally
3. Click on any terminal pane to focus it
4. Create more splits from any focused pane
5. Close splits with `Ctrl+Shift+W` or by typing `exit`

## Technical Details

### Key Changes

The following files were modified to implement split terminal support:

- **terminal/terminal-window.c**: Core split/collapse logic, keyboard shortcuts, focus tracking
- **terminal/terminal-window.h**: Added GtkPaned support in window structure
- **terminal/terminal-screen.c**: Modified child-exited and EOF handlers to use signal-based closing
- **terminal/terminal-preferences.c**: Added split shortcut preferences
- **terminal/terminal-preferences-dialog.c**: Added UI for split shortcuts configuration
- **terminal/terminal-widget.c**: Focus handling improvements
- **terminal/terminal-window-dropdown.c**: Dropdown compatibility fixes

### How It Works

1. **Splitting**: When you split a terminal, a `GtkPaned` container is created, the current terminal is moved into one side, and a new terminal is created in the other side.

2. **Nested Splits**: Splits can be nested - splitting an already-split terminal creates a new `GtkPaned` inside the existing one, allowing complex layouts.

3. **Collapsing**: When closing a split, the code detects if the parent is a `GtkPaned`, removes it, and moves the remaining terminal back to the notebook (or parent paned), properly cleaning up all widgets.

4. **Signal-Based Closing**: Instead of directly destroying terminal screens when a shell exits, the code emits the `CLOSE_TAB` signal to ensure proper split cleanup and prevent double-destruction issues.

## Known Issues

None currently! The split functionality is stable and handles edge cases properly.

## Contributing

This is a personal fork with split terminal functionality. If you find bugs or have improvements, feel free to open issues or pull requests.

## Original Project

Based on [XFCE4 Terminal](https://gitlab.xfce.org/apps/xfce4-terminal)

## License

GPL-2.0 - Same as upstream XFCE4 Terminal
