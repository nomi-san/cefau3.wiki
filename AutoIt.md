# AutoIt
### Main functions
- Cefau3
	```autoit
	; Startup, load library from dll.
	Cef_Start($CefLibraryDir = @ScriptDir & '\cef')

	; Enable hight DPI support, for win 7 or later.
	Cef_EnableHighDPI()

	; Initialaze to create Cef handler, return pointer of class.
	Cef_Init($hInstance = Null)

	; Create Cef window as child, if position & size is zero, Cef will full size of client window.
	Cef_Create(Byref $Cef, $hParent, $sURL, $iLeft = 0, $iTop = 0, $iWidth = 0, $iHeight = 0)

	; Create Cef window as popup.
	Func Cef_CreatePopup(Byref $Cef, $hParent, $sURL, $sName, $iLeft, $iTop, $iWidth, $iHeight)


	; Get handle of Cef window.
	Cef_GetHandle($Cef)

	; Get main instance from dll module.
	Cef_GetMainInstance()


	; Exit message loop, some problem, it not work.
	Cef_ExitMessageLoop($iExitCode = 0)

	; Go back.
	Cef_GoBack($Cef)

	; Go forward.
	Cef_GoForward($Cef)

	; Can go back.
	Cef_CanGoBack($Cef)

	; Can go forward.
	Cef_CanGoForward($Cef)

	; Reload web page.
	Cef_Reload($Cef)

	; Stop load
	Cef_StopLoad($Cef)

	; Load a URL.
	Cef_LoadURL($Cef, $sURL)

	; Get current URL.
	Cef_GetURL($Cef, $sURL)

	; Set full size with current parent window client.
	Cef_FullSize($Cef)

	; Execute JavaScript code in main frame.
	Cef_ExecuteJs($Cef, $sCode)

	; Send cut.
	Cef_Cut($Cef)

	; Send copy.
	Cef_Copy($Cef)

	; Send paste.
	Cef_Paste($Cef)

	; Send delete.
	Cef_Delete($Cef)
	
	; Send undo.
	Cef_Undo($Cef)

	; Send redo.
	Cef_Redo($Cef)

	; Send select all.
	Cef_SelectAll($Cef)

	; View source code in current web page.
	Cef_ViewSource($Cef)

	; Get name.
	Cef_GetName($Cef)

	; Is focus window.
	Cef_IsFocused($Cef)

	; Is main frame window.
	Cef_IsMain($Cef)

	; Require thread for multi-window (optional). If bug, please add Cef_RequireUI() in your function.
	Cef_RequireUI()
	Cef_RequireFILE()
	Cef_RequireIO()
	```