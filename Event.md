- Event	
- 
	```autoit

	; Please see example below, not change function parameters or return value!
	;//////////////////////////////////////////////////////////////////////////

	Cef_OnTitleChange($Cef, "_OnTitleChange")
	Func _OnTitleChange($Cef, $CefBrowser, $sTitle)

		; $Cef for Cef_...($Cef, ...)
		; $CefBrowser for CefBrowser_...($CefBrowser, ...) see "browser.au3"
		; do something
		; this function no return value, use "Return" for end function

	EndFunc

	;//////////////////////////////////////////////////////////////////////////

	Cef_OnAfterCreated($Cef, "_OnAfterCreated")
	Func _OnAfterCreated($Cef, $CefBrowser)

		; do something

	EndFunc

	;//////////////////////////////////////////////////////////////////////////

	Cef_OnBeforeClose($Cef, "_OnBeforeClose")
	Func _OnBeforeClose($Cef, $CefBrowser)

		; do something

	EndFunc

	;//////////////////////////////////////////////////////////////////////////

	Cef_OnBeforeContextMenu($Cef, "_OnBeforeContextMenu")
	Func _OnBeforeContextMenu($Cef, $CefBrowser, $CefFrame, $CefContextMenuParam, $CefMenuModel)

		; do something

	EndFunc

	;//////////////////////////////////////////////////////////////////////////

	Cef_OnPreKeyEvent($Cef, "_OnPreKeyEvent")
	Func _OnPreKeyEvent($Cef, $CefBrowser, $sCharacter, $isSystemKey, $iNativeCode, $iWindowCode, $lpMSG, $isKeyShortcut)

		; do something
		;Return false

	EndFunc

	;//////////////////////////////////////////////////////////////////////////

	Cef_OnKeyEvent($Cef, "_OnKeyEvent")
	Func _OnKeyEvent($Cef, $CefBrowser, $sCharacter, $isSystemKey, $iNativeCode, $iWindowCode, $lpMSG)

		; do something
		;Return false

	EndFunc

	;//////////////////////////////////////////////////////////////////////////

	Cef_OnAddressChange($Cef, "_OnAddressChange")
	Func _OnAddressChange($Cef, $CefBrowser, $CefFrame, $sURL)

		; do something

	EndFunc

	;//////////////////////////////////////////////////////////////////////////

	Cef_OnFaviconURLChange($Cef, "_OnFaviconURLChange")
	Func _OnFaviconURLChange($Cef, $CefBrowser, $sIconURL)

		; do something

	EndFunc

	;//////////////////////////////////////////////////////////////////////////

	Cef_OnFullscreenModeChange($Cef, "_OnFullscreenModeChange")
	Func _OnFullscreenModeChange($Cef, $CefBrowser, $bFullScreen)

		; do something

	EndFunc

	;//////////////////////////////////////////////////////////////////////////

	Cef_OnTooltip($Cef, "_OnTooltip")
	Func _OnTooltip($Cef, $CefBrowser, $sTooltipText)

		; do something
		; Return false to allow the browser to display the tooltip

	EndFunc

	;//////////////////////////////////////////////////////////////////////////

	Cef_OnStatusMessage($Cef, "_OnStatusMessage")
	Func _OnStatusMessage($Cef, $CefBrowser, $sStatusValue)

		; do something
		; Return true to stop the message from being output to the console

	EndFunc

	;//////////////////////////////////////////////////////////////////////////

	Cef_OnConsoleMessage($Cef, "_OnConsoleMessage")
	Func _OnConsoleMessage($Cef, $CefBrowser, $sMessage, $sSource)

		; do something
		; Return true to stop the message from being output to the console

	EndFunc

	;//////////////////////////////////////////////////////////////////////////

	Cef_OnLoadingStateChange($Cef, "_OnLoadingStateChange")
	Func _OnLoadingStateChange($Cef, $CefBrowser, $isLoading, $canGoBack, $canGoForward)

		; do something

	EndFunc

	;//////////////////////////////////////////////////////////////////////////

	Cef_OnLoadStart($Cef, "_OnLoadStart")
	Func _OnLoadStart($Cef, $CefBrowser, $CefDragData, $CefFrame, $iTransitionType)

		; $iTransitionType, see "constants.au3"
		; do something

	EndFunc

	;//////////////////////////////////////////////////////////////////////////

	Cef_OnLoadEnd($Cef, "_OnLoadEnd")
	Func _OnLoadEnd($Cef, $CefBrowser, $CefDragData, $CefFrame, $iHttpStatusCode)

		; do something

	EndFunc

	;//////////////////////////////////////////////////////////////////////////

	Cef_OnLoadError($Cef, "_OnLoadError")
	Func _OnLoadError($Cef, $CefBrowser, $CefFrame, $iErrorCode, $sErrorText, $sFailed_UEL)

		; do something

	EndFunc

	;//////////////////////////////////////////////////////////////////////////

	Cef_OnDragEnter($Cef, "_OnDragEnter")
	Func _OnDragEnter($Cef, $CefBrowser, $CefDragData, $iDragOperation)

		; $iDragOperation, see "constants.au3"
		; do something

		; Return true for cancel drag event

	EndFunc

	;//////////////////////////////////////////////////////////////////////////

	Cef_OnDraggableRegionsChanged($Cef, "_OnDraggableRegionsChanged")
	Func _OnDraggableRegionsChanged($Cef, $CefBrowser)

		; do something

	EndFunc

	```