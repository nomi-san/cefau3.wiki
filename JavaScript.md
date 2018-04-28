## JavaScript

### app object
- Use for current frame.
- Method lists:
	```js
	// Load a URL
	LoadURL(<string> url)
	// Go to back page
	GoBack() 
	// Go to forward page
	GoForward()
	// Can go back
	CanGoBack() => <bool>
	// Can go forward
	CanGoForward() => <bool>
	// Reload
	Reload()
	// Stop load
	StopLoad()
	// Is loading
	IsLoading() => <bool>
	```
- Example:
	```js
	app.LoadURL("https://google.com");
	var canGoBack = app.CanGoBack();
	```
### main object
- Use for main frame (CEF window created first).
- Method lists:
	```js
	// Minimize window
	Minimize()
	// Maximize window
	Maximize()
	// Restore window
	Restore()
	// Hide window
	Hide()
	// Show window 
	Show()
	// Set window ontop
	SetOntop([<int> ontop = 1])
	// Change window title
	ChangeTitle(<string> title)
	// Print
	Print(<string | number | bool> value)
	// Message beep
	MsgBeep([<uint> rate])
	// Message box
	MsgBox(<string> title, <string> text, [<uint> flag = 0], [<handle> parent = 0]) => <int>
	// Call AutoIt pointer function
	Call(<uint> pointer, [<any> param])
	// Send to window message
	SendMessage(<handle> window, <uint> message, <string | number> w_param, <string| number> l_param) => <int>
	// Message box (MessageBox in C)
	MessageBox(<handle> window, <string> text, <string> title, [<uint> flag = 0]) => <int>
	// Load a URL
	LoadURL(<string> url)
	// Go back
	GoBack()
	// Go forward
	GoForward()
	// Can go back
	CanGoBack() => <bool>
	// Can go forward
	CanGoForward() => <bool>
	// Reload
	Reload()
	// Stop load
	StopLoad()
	// Is loading
	IsLoading() => <bool>
	```
- Example:
	```js
	main.MsgBox("Hello", "I'm messagebox from MsgBox function.");
	```
### au3 object
- Like AutoIt3 function (some different =]]).
- Method list:
	```js
	// Initialize, optional
	Init()
	// Get error code
	error() => <int>
	// Set AutoIt option
	AutoItSetOption(<string> option, <int> value) => <int>
	// Get text in clipboard
	ClipGet() => <string>
	// Put text to clipboard
	CliptPut(<string> text)
	// Is Admin?
	IsAdmin() => <int>
	// Click control
	ControlClick(<string | handle> window, <string> win_text = "", <string | handle> control, [<string> mouse_btn = "LEFT"], [<int> nclick = 1], [<int> x], [<int> y]) => <int>
	// Send command to control
	ControlCommand(<string | handle> window, <string> win_text = "", <string | handle> control, <string> command, [<string> parameter]) => <string>
	// Disable control
	ControlDisable(<string | handle> window, <string> win_text = "", <string | handle> control)
	// Enable control
	ControlEnable(<string | handle> window, <string> win_text = "", <string | handle> control)
	// Focus control
	ControlFocus(<string | handle> window, <string> win_text = "", <string | handle> control)
	// Get control handle
	ControlGetHandle(<string | handle> window, <string> win_text = "", <string> control) => <handle>
	// Get position of control
	ControlGetPos(<string | handle> window, <string> win_text = "", <string | handle> control, [<int> mode = 0]) => {<int> x, <int> x, <int> width, <int> height}
	// Get control text
	ControlGetText(<string | handle> window, <string> win_text = "", <string | handle> control) => <string> control_text
	// Hide control
	ControlHide(<string | handle> window, <string> win_text = "", <string | handle> control)
	// Move control
	ControlMove(<string | handle> window, <string> win_text = "", <string | handle> control, <int> x, <int> y, [<int> width = -1], [<int> height = -1]) => <int> state
	// Send text to control
	ControlSend(<string | handle> window, <string> win_text = "", <string | handle> control, <string> send, [<int> mode]) => <int> state
	// Set control text
	ControlSetText(<string | handle> window, <string> win_text = "", <string | handle> control, <string> newtext) => <int> state
	// Show control
	ControlShow(<string | handle> window, <string> win_text = "", <string | handle> control)
	// Mouse click
	MouseClick([<string> mouse_btn = "LEFT"], [<int> x], [<int> y], [<int> nclick = 1], [<int> speed = -1]) => <int> state
	// Mouse click & drag
	MouseClickDrag(<string> mouse_btn, <int> x1, <int> y1, <int> x2, <int> y2, [<int> speed = -1]) => <int> state
	// Mouse click down
	MouseClickDown([<string> mouse_btn = "LEFT"]) => <int> state
	// Mouse get cursor ID
	MouseGetCursor() => <int> cursor
	// Get mouse position
	MouseGetPos() => {int x, int y}
	// Move mouse
	MouseMove(<int> x, <int> y, [<int> speed = -1]) => <int> state
	// Release mouse button
	MouseUp([<string> mouse_btn = "LEFT"])
	// Wheel mouse
	MouseWheel(<string> direction, [<int> click = 1])
	// Set option
	Opt(<string> option, <int> value) => <int> state
	// Pixel checksum
	PixelChecksum(<int> left, <int> top, <int> right, <int> bottom, [<int> step = 1]) => <int> bool
	// Pixel get color
	PixelGetColor([<int> x], [<int> y]) => <int> dec_color
	// Pixel search
	PixelSearch(<int> left, <int> top, <int> right, <int> bottom, <uint> color, [<int> shade_var = 0], [<int> step = 1])
	// Close process
	ProcessClose(<string> processname) => <int>
	// Check process exist, return proces ID
	ProcessExists(<string> processname) => <int> process_id
	// Set process priority
	ProcessSetPriority(<string> processname, <int> priority) => <int> state
	// Wait for process
	ProcessWait(<string> processname, [<int> timeout]) => <int>
	// Wait for process close
	ProcessWaitClose(<string> processname, [<int> timeout]) => <int>
	// Run program
	Run(<string> program, [<string> dir = ""], [<int> show = 1]) => <int>
	// Run and wait for program
	RunWait(<string> program, [<string> dir = ""], [<int> show = 1]) => <int>
	// Run as
	RunAs(<string> user, <string> domain, <string> password, <int> logon_flag, <string> program, [<string> dir = ""], [<int> show = 1]) => <int>
	// Run as wait
	RunAsWait(<string> user, <string> domain, <string> password, <int> logon_flag, <string> program, [<string> dir = ""], [<int> show = 1]) => <int>
	// Send key or text
	Send(<string> code, [<int> mode = 0])
	// Shutdown window
	Shutdown(<int> flags) => <int>
	// Sleep
	Sleep([<int> milliseconds = 10])
	// Tool tip
	ToolTip(<string> tip, [<int> x], [<int> y])
	// Activate window
	WinActivate(<string | handle> window, [<string> win_text = ""]) => <int>
	// Active window
	WinActive(<string | handle> window, [<string> win_text =""]) => <int>
	// Close window
	WinClose(<string | handle> window, [<string> win_text = ""]) => <int>
	// Check window exist
	WinExists(<string | handle> window, [<string> win_text = ""]) => <int>
	// Get window caret position
	WinGetCaretPos() => {<int> x, <int> y}
	// Get window client size
	WinGetClientSize(<string | handle> window, [<string> text]) => {<int> width, <int> height}
	// Get window position
	WinGetPos(<string | handle> window, <string> win_text = "") => {<int> x, <int> y}
	// Get window process ID
	WinGetProcess(<string | handle> window, <string> win_text = "") => <uint>
	// Get window state
	WinGetState(<string | handle> window, <string> win_text = "", <>) => <int>
	// Get window text
	WinGetText(<string | handle> window, <string> win_text = "", <>) => <string>
	// Get widnow tilte
	WinGetTitle(<string | handle> window, <string> win_text = "") => <string>
	// Get window handle
	WinGetHandle(<string> window, <string> text = "") => <handle>
	// Kill window
	WinKill(<string | handle> window, [<string> win_text = ""]) => <int>
	// Select window menu item
	WinMenuSelectItem(<string | handle> window, <string> win_text = "", <string> item_1, [<string> item_2], [<string> item_N], ...) => <int>
	// Minimize all window
	WinMinimizeAll()
	// Undo all window minimized
	WinMinimizeAllUndo()
	// Move window
	WinMove(<string | handle> window, <string> win_text = "", <int> x, <int> y, [<int> width = -1], [<int> height = -1]) => <int>
	// Set window ontop
	WinSetOnTop(<string | handle> window, <string> win_text = "", [<int> flag = 1]) => <int>
	// Set window show flags
	WinSetState(<string | handle> window, <string> win_text = "", <int> flag) => <int>
	// Set window title
	WinSetTitle(<string | handle> window, <string> win_text = "", <string> newtitle) => <int>
	// Set window transparent
	WinSetTrans(<string | handle> window, <string> win_text = "", <int> transparent) => <int>
	// Wait for window arrive
	WinWait(<string | handle> window, <string> win_text = "", [<int> timeout = 0]) => <int>
	// Wait for window active
	WinWaitActive(<string | handle> window, <string> win_text = "", [<int> timeout = 0]) => <int>
	// Wait for window closed
	WinWaitClose(<string | handle> window, <string> win_text = "", [<int> timeout = 0]) => <int>
	// Wait for window not active
	WinWaitNotActive(<string | handle> window, <string> win_text = "", [<int> timeout = 0]) => <int>
	```
