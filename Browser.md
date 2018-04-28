- **Browser**
	```autoit
	; Can go back.
	CefBrowser_CanGoBack($CefBrowser)

	; Can go forward.
	CefBrowser_CanGoForward($CefBrowser)

	; Stop load.
	CefBrowser_StopLoad($CefBrowser)

	; Go forward.
	CefBrowser_GoForward($CefBrowser)

	; Go back.
	CefBrowser_GoBack($CefBrowser)

	; Is loading.
	CefBrowser_IsLoading($CefBrowser)

	; Is popup.
	CefBrowser_IsPopup($CefBrowser)

	; Has a document.
	CefBrowser_HasDocument($CefBrowser)

	; Reload.
	CefBrowser_Reload($CefBrowser)

	; Get ID.
	CefBrowser_GetIdentifier($CefBrowser)

	; Reload ignore cache.
	CefBrowser_ReloadIgnoreCache($CefBrowser)

	; Get frame count.
	CefBrowser_GetFrameCount($CefBrowser)

	; Get browser host => CefBrowserHost.
	CefBrowser_GetHost($CefBrowser)

	; Get main frame => CefFrame.
	CefBrowser_GetMainFrame($CefBrowser)
	```

-	**Browser Host**
	```autoit
	; Start download a file with URL.
	CefBrowserHost_StartDownload($CefBrowserHost, $sURL)

	; Close dev tools.
	CefBrowserHost_CloseDevTools($CefBrowserHost)

	; Close browser, force close if needed.
	CefBrowserHost_CloseBrowser($CefBrowserHost, $bForce)

	; Add a word to dictionary to fix grammar.
	CefBrowserHost_AddWordToDictionary($CefBrowserHost, $sWord)

	; Find text.
	CefBrowserHost_Find($CefBrowserHost, $ID, $sText, $bForward = True, $bMatchcase = False, $bNext = True)

	; Get browser => CefBrowser.
	CefBrowserHost_GetBrowser($CefBrowserHost)

	; Get opener window handle => HWND.
	CefBrowserHost_GetOpenerWindowHandle($CefBrowserHost)

	; Get window handle, it's CEF window => HWND.
	CefBrowserHost_GetWindowHandle($CefBrowserHost)

	; Get window frame rate => int.
	CefBrowserHost_GetWindowlessFrameRate($CefBrowserHost)

	; Get zoom level => double.
	CefBrowserHost_GetZoomLevel($CefBrowserHost)

	; If exist dev tools => bool.
	CefBrowserHost_HasDevTools($CefBrowserHost)

	; If exist view control => bool.
	CefBrowserHost_HasView($CefBrowserHost)

	; Print.
	CefBrowserHost_Print($CefBrowserHost)

	; Stop finding.
	CefBrowserHost_StopFinding($CefBrowserHost, $bClearSelection)

	; Try close browser.
	CefBrowserHost_TryCloseBrowser($CefBrowserHost, $bClearSelection)

	; Set zoom level.
	CefBrowserHost_SetZoomLevel($CefBrowserHost, $ZoomLevel)

	; Show dev tools.
	CefBrowserHost_ShowDevTools($CefBrowserHost, $hParent, $sWinName, $iLeft, $iTop, $iPointer_X, $iPointer_Y)

	; Set windowless frame rate.
	CefBrowserHost_SetWindowlessFrameRate($CefBrowserHost, $iFramerate)

	; Set focus.
	CefBrowserHost_SetFocus($CefBrowserHost, $bFocus)

	```