
- **Frame function list**

	```autoit
	; Send copy.
	CefFrame_Copy($CefFrame)

	; Send cut.
	CefFrame_Cut($CefFrame)

	; Send paste.
	CefFrame_Paste($CefFrame)

	; Send delete.
	CefFrame_Delete($CefFrame)

	; Send select all.
	CefFrame_SelectAll($CefFrame)

	; Get CefBrowser pointer.
	CefFrame_GetBrowser($CefFrame)

	; Get name.
	CefFrame_GetName($CefFrame)

	; Get ID.
	CefFrame_GetIdentifier($CefFrame)

	; Get parent frame => CefFrame.
	CefFrame_GetParent($CefFrame)

	; Execute JavaScript.
	CefFrame_ExecuteJavaScript($CefFrame, $sURL, $sCode)

	; Get text.
	CefFrame_GetText($CefFrame)

	; View source code.
	CefFrame_ViewSource($CefFrame)

	; Send undo.
	CefFrame_Undo($CefFrame)

	; Send redo.
	CefFrame_Redo($CefFrame)

	; Load URL.
	CefFrame_LoadURL($CefFrame, $sURL)
	```