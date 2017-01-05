#Status of the migration of UIKit controls to XAML
We announced back in [July](https://github.com/Microsoft/WinObjC/issues/654) that part of our new UIKit approach included re-implementing the UIKit controls to have them backed by XAML controls. So far, we migrated [UITextField](#uitextfield), [UISlider](#uislider), [UIActivityIndicatorView](#uiactivityindicatorview), [UIScrollView](#uiscrollview) and [UIButton](#uibutton). We created issues on GitHub when publishing some of these changes but we also wanted to share here a full status of what has been done so far and what's coming next.

## UITextField
The XAML-backed implementation of UITextField (using XAML Textbox and PasswordBox controls) was first released on [May 5, 2016](https://github.com/Microsoft/WinObjC/releases/tag/0.1.160505) and you can find more details about what methods and properties are supported with this implementation [here](https://github.com/Microsoft/WinObjC/issues/483).
One thing we lost with the new implementation is the participation of the UITextField control in the iOS hit-testing mechanism. That means, for instance, that scrolling on a UITextField embedded in a view will no longer trigger the view to scroll. The view will only scroll if the gesture is being done outside of the UITextField.

## UISlider
The XAML-backed implementation of UISlider (using a XAML Slider) was first released on [July 5, 2016](https://github.com/Microsoft/WinObjC/releases/tag/0.1.160715) and here's the list of changes that came with this new implementation:
<table class="tg">
  <tr>
    <th class="tg-yw4l">Feature</th>
    <th class="tg-yw4l">Previous Implementation</th>
    <th class="tg-yw4l">XAML-backed Implementation</th>
  </tr>
  <tr>
    <td class="tg-yw4l">value</td>
    <td class="tg-yw4l">Yes</td>
    <td class="tg-yw4l">Yes</td>
  </tr>
  <tr>
    <td class="tg-yw4l">minimumValue</td>
    <td class="tg-yw4l">Yes</td>
    <td class="tg-yw4l">Yes</td>
  </tr>
  <tr>
    <td class="tg-yw4l">maximumValue</td>
    <td class="tg-yw4l">Yes</td>
    <td class="tg-yw4l">Yes</td>
  </tr>
  <tr>
    <td class="tg-yw4l">continuous</td>
    <td class="tg-yw4l">Yes</td>
    <td class="tg-yw4l">Yes</td>
  </tr>
  <tr>
    <td class="tg-yw4l">minimumTrackTintColor</td>
    <td class="tg-yw4l">No</td>
    <td class="tg-yw4l">No</td>
  </tr>
  <tr>
    <td class="tg-yw4l">maximumTrackTintColor</td>
    <td class="tg-yw4l">No</td>
    <td class="tg-yw4l">No</td>
  </tr>
  <tr>
    <td class="tg-yw4l">thumbTintColor</td>
    <td class="tg-yw4l">No</td>
    <td class="tg-yw4l"><b>Yes</b></td>
  </tr>
  <tr>
    <td class="tg-yw4l">minimumValueImage</td>
    <td class="tg-yw4l">Yes</td>
    <td class="tg-yw4l"><b>No</b></td>
  </tr>
  <tr>
    <td class="tg-yw4l">maximumValueImage</td>
    <td class="tg-yw4l">Yes</td>
    <td class="tg-yw4l"><b>No</b></td>
  </tr>
  <tr>
    <td class="tg-yw4l">currentMinimumTrackImage</td>
    <td class="tg-yw4l">Yes</td>
    <td class="tg-yw4l"><b>No</b></td>
  </tr>
  <tr>
    <td class="tg-yw4l">currentMaximumTrackImage</td>
    <td class="tg-yw4l">No</td>
    <td class="tg-yw4l">No</td>
  </tr>
  <tr>
    <td class="tg-yw4l">currentThumbImage</td>
    <td class="tg-yw4l">Yes</td>
    <td class="tg-yw4l"><b>No</b></td>
  </tr>
  <tr>
    <td class="tg-yw4l">- setValue:animated:</td>
    <td class="tg-yw4l">Partial</td>
    <td class="tg-yw4l">Partial</td>
  </tr>
  <tr>
    <td class="tg-yw4l">- setMaximumTrackImage:forState:</td>
    <td class="tg-yw4l">Yes</td>
    <td class="tg-yw4l"><b>No</b></td>
  </tr>
  <tr>
    <td class="tg-yw4l">- setMinimumTrackImage:forState:</td>
    <td class="tg-yw4l">Yes</td>
    <td class="tg-yw4l"><b>No</b></td>
  </tr>
  <tr>
    <td class="tg-yw4l">- setThumbImage:forState:</td>
    <td class="tg-yw4l">Yes</td>
    <td class="tg-yw4l"><b>No</b></td>
  </tr>
  <tr>
    <td class="tg-yw4l">- thumbImageForState:</td>
    <td class="tg-yw4l">No</td>
    <td class="tg-yw4l">No</td>
  </tr>
  <tr>
    <td class="tg-yw4l">- maximumTrackImageForState:</td>
    <td class="tg-yw4l">No</td>
    <td class="tg-yw4l">No</td>
  </tr>
  <tr>
    <td class="tg-yw4l">- minimumTrackImageForState:</td>
    <td class="tg-yw4l">No</td>
    <td class="tg-yw4l">No</td>
  </tr>
  <tr>
    <td class="tg-yw4l">trackRectForBounds</td>
    <td class="tg-yw4l">No</td>
    <td class="tg-yw4l">No</td>
  </tr>
  <tr>
    <td class="tg-yw4l">minimumValueImageRectForBounds</td>
    <td class="tg-yw4l">No</td>
    <td class="tg-yw4l">No</td>
  </tr>
  <tr>
    <td class="tg-yw4l">maximumValueImageRectForBounds</td>
    <td class="tg-yw4l">No</td>
    <td class="tg-yw4l">No</td>
  </tr>
  <tr>
    <td class="tg-yw4l">thumbRectForBounds:trackRect:value</td>
    <td class="tg-yw4l">No</td>
    <td class="tg-yw4l">No</td>
  </tr>
</table>

## UIActivityIndicatorView
The XAML-backed implementation of UIActivityIndicatorView (using a XAML Progress Ring) was first released on [July 5, 2016](https://github.com/Microsoft/WinObjC/releases/tag/0.1.160715) and here's the list of changes that came with this new implementation:
<table class="tg">
  <tr>
    <th class="tg-yw4l">Feature</th>
    <th class="tg-yw4l">Previous Implementation</th>
    <th class="tg-yw4l">XAML-backed Implementation</th>
  </tr>
  <tr>
    <td class="tg-yw4l">- initWithActivityIndicatorStyle</td>
    <td class="tg-yw4l">Caveat</td>
    <td class="tg-yw4l"><b>Yes</b></td>
  </tr>
  <tr>
    <td class="tg-yw4l">- initWithCoder:</td>
    <td class="tg-yw4l">Yes</td>
    <td class="tg-yw4l">Yes</td>
  </tr>
  <tr>
    <td class="tg-yw4l">- initWithFrame:</td>
    <td class="tg-yw4l">Yes</td>
    <td class="tg-yw4l">Yes</td>
  </tr>
  <tr>
    <td class="tg-yw4l">- startAnimating</td>
    <td class="tg-yw4l">Yes</td>
    <td class="tg-yw4l">Yes</td>
  </tr>
  <tr>
    <td class="tg-yw4l">- stopAnimating</td>
    <td class="tg-yw4l">Yes</td>
    <td class="tg-yw4l">Yes</td>
  </tr>
  <tr>
    <td class="tg-yw4l">activityIndicatorViewStyle</td>
    <td class="tg-yw4l">Yes</td>
    <td class="tg-yw4l">Yes</td>
  </tr>
  <tr>
    <td class="tg-yw4l">color</td>
    <td class="tg-yw4l">Yes</td>
    <td class="tg-yw4l">Yes</td>
  </tr>
  <tr>
    <td class="tg-yw4l">hideWhenStopped</td>
    <td class="tg-yw4l">Yes</td>
    <td class="tg-yw4l"><b>Caveat</b></td>
  </tr>
  <tr>
    <td class="tg-yw4l">isAnimating</td>
    <td class="tg-yw4l">Yes</td>
    <td class="tg-yw4l">Yes</td>
  </tr>
  <tr>
    <td class="tg-yw4l">UIActivityIndicatorViewStyleGray</td>
    <td class="tg-yw4l">Yes</td>
    <td class="tg-yw4l">Yes</td>
  </tr>
  <tr>
    <td class="tg-yw4l">UIActivityIndicatorViewStyleWhite</td>
    <td class="tg-yw4l">Yes</td>
    <td class="tg-yw4l">Yes</td>
  </tr>
  <tr>
    <td class="tg-yw4l">UIActivityIndicatorViewStyleWhiteLarge</td>
    <td class="tg-yw4l">Yes</td>
    <td class="tg-yw4l">Yes</td>
  </tr>
</table>

## UIScrollView
The XAML-backed implementation of UIScrollView (using a XAML ScrollViewer control) was first published on [September 6, 2016](https://github.com/Microsoft/WinObjC/releases/tag/0.1.160906) and here is the list of changes that came with this implementation:
<table class="tg">
  <tr>
    <th class="tg-yw4l">Feature</th>
    <th class="tg-yw4l">Previous Implementation</th>
    <th class="tg-yw4l">XAML-backed Implementation</th>
  </tr>
  <tr>
    <td class="tg-yw4l">- setContentOffset:animated:</td>
    <td class="tg-yw4l">Yes</td>
    <td class="tg-yw4l">Yes</td>
  </tr>
  <tr>
    <td class="tg-yw4l">contentOffset</td>
    <td class="tg-yw4l">Yes</td>
    <td class="tg-yw4l">Yes</td>
  </tr>
  <tr>
    <td class="tg-yw4l">contentSize</td>
    <td class="tg-yw4l">Yes</td>
    <td class="tg-yw4l">Yes</td>
  </tr>
  <tr>
    <td class="tg-yw4l">contentInset</td>
    <td class="tg-yw4l">Yes</td>
    <td class="tg-yw4l">Yes</td>
  </tr>
  <tr>
    <td class="tg-yw4l">scrollEnabled</td>
    <td class="tg-yw4l">Yes</td>
    <td class="tg-yw4l">Yes</td>
  </tr>
  <tr>
    <td class="tg-yw4l">directionalLockEnabled</td>
    <td class="tg-yw4l">No</td>
    <td class="tg-yw4l"><b>Yes</b></td>
  </tr>
  <tr>
    <td class="tg-yw4l">scrollsToTop</td>
    <td class="tg-yw4l">No</td>
    <td class="tg-yw4l">No</td>
  </tr>
  <tr>
    <td class="tg-yw4l">- scrollRectToVisible:animated:</td>
    <td class="tg-yw4l">Yes</td>
    <td class="tg-yw4l">Yes</td>
  </tr>
  <tr>
    <td class="tg-yw4l">pagingEnabled</td>
    <td class="tg-yw4l">Yes</td>
    <td class="tg-yw4l">Yes</td>
  </tr>
  <tr>
    <td class="tg-yw4l">bounces</td>
    <td class="tg-yw4l">Yes</td>
    <td class="tg-yw4l"><b>No</b></td>
  </tr>
  <tr>
    <td class="tg-yw4l">alwaysBounceVertical</td>
    <td class="tg-yw4l">Yes</td>
    <td class="tg-yw4l"><b>No</b></td>
  </tr>
  <tr>
    <td class="tg-yw4l">alwaysBounceHorizontal</td>
    <td class="tg-yw4l">Yes</td>
    <td class="tg-yw4l"><b>No</b></td>
  </tr>
  <tr>
    <td class="tg-yw4l">- touchesShouldBegin:withEvent:inContentView:</td>
    <td class="tg-yw4l">No</td>
    <td class="tg-yw4l">No</td>
  </tr>
  <tr>
    <td class="tg-yw4l">- touchesShouldCancelInContentView:</td>
    <td class="tg-yw4l">No</td>
    <td class="tg-yw4l">No</td>
  </tr>
  <tr>
    <td class="tg-yw4l">delaysContentTouches</td>
    <td class="tg-yw4l">No</td>
    <td class="tg-yw4l">No</td>
  </tr>
  <tr>
    <td class="tg-yw4l">decelerationRate</td>
    <td class="tg-yw4l">No</td>
    <td class="tg-yw4l">No</td>
  </tr>
  <tr>
    <td class="tg-yw4l">dragging</td>
    <td class="tg-yw4l">Yes</td>
    <td class="tg-yw4l">Yes</td>
  </tr>
  <tr>
    <td class="tg-yw4l">tracking</td>
    <td class="tg-yw4l">Yes</td>
    <td class="tg-yw4l">Yes</td>
  </tr>
  <tr>
    <td class="tg-yw4l">decelerating</td>
    <td class="tg-yw4l">Yes</td>
    <td class="tg-yw4l">Yes</td>
  </tr>
  <tr>
    <td class="tg-yw4l">indicatorStyle</td>
    <td class="tg-yw4l">No</td>
    <td class="tg-yw4l">No</td>
  </tr>
  <tr>
    <td class="tg-yw4l">showsHorizontalScrollIndicator</td>
    <td class="tg-yw4l">Yes</td>
    <td class="tg-yw4l">Yes</td>
  </tr>
  <tr>
    <td class="tg-yw4l">showsVerticalScrollIndicator</td>
    <td class="tg-yw4l">Yes</td>
    <td class="tg-yw4l">Yes</td>
  </tr>
  <tr>
    <td class="tg-yw4l">- flashScrollIndicators</td>
    <td class="tg-yw4l">No</td>
    <td class="tg-yw4l">No</td>
  </tr>
  <tr>
    <td class="tg-yw4l">panGestureRecognizer</td>
    <td class="tg-yw4l">Yes</td>
    <td class="tg-yw4l"><b>No</b></td>
  </tr>
  <tr>
    <td class="tg-yw4l">pinchGestureRecognizer</td>
    <td class="tg-yw4l">Yes</td>
    <td class="tg-yw4l"><b>No</b></td>
  </tr>
  <tr>
    <td class="tg-yw4l">- zoomToRect:animated:</td>
    <td class="tg-yw4l">Yes</td>
    <td class="tg-yw4l">Yes</td>
  </tr>
  <tr>
    <td class="tg-yw4l">zoomScale</td>
    <td class="tg-yw4l">Yes</td>
    <td class="tg-yw4l">Yes</td>
  </tr>
  <tr>
    <td class="tg-yw4l">- setZoomScale:animated:</td>
    <td class="tg-yw4l">Yes</td>
    <td class="tg-yw4l">Yes</td>
  </tr>
  <tr>
    <td class="tg-yw4l">maximumZoomScale</td>
    <td class="tg-yw4l">Yes</td>
    <td class="tg-yw4l">Yes</td>
  </tr>
  <tr>
    <td class="tg-yw4l">minimumZoomScale</td>
    <td class="tg-yw4l">Yes</td>
    <td class="tg-yw4l">Yes</td>
  </tr>
  <tr>
    <td class="tg-yw4l">zoomBouncing</td>
    <td class="tg-yw4l">Yes</td>
    <td class="tg-yw4l"><b>No</b></td>
  </tr>
  <tr>
    <td class="tg-yw4l">zooming</td>
    <td class="tg-yw4l">Yes</td>
    <td class="tg-yw4l">Yes</td>
  </tr>
  <tr>
    <td class="tg-yw4l">bouncesZoom</td>
    <td class="tg-yw4l">Yes</td>
    <td class="tg-yw4l"><b>No</b></td>
  </tr>
  <tr>
    <td class="tg-yw4l">Double tap auto-zooming</td>
    <td class="tg-yw4l">Yes</td>
    <td class="tg-yw4l">Yes</td>
  </tr>
  <tr>
    <td class="tg-yw4l">delegate</td>
    <td class="tg-yw4l">Yes</td>
    <td class="tg-yw4l">Yes</td>
  </tr>
  <tr>
    <td class="tg-yw4l">- scrollViewDidScroll:</td>
    <td class="tg-yw4l">Yes</td>
    <td class="tg-yw4l">Yes</td>
  </tr>
  <tr>
    <td class="tg-yw4l">- scrollViewWillBeginDragging:</td>
    <td class="tg-yw4l">Yes</td>
    <td class="tg-yw4l">Yes</td>
  </tr>
  <tr>
    <td class="tg-yw4l">- scrollViewWillEndDragging:withVelocity:targetContentOffset:</td>
    <td class="tg-yw4l">Yes</td>
    <td class="tg-yw4l">Yes</td>
  </tr>
  <tr>
    <td class="tg-yw4l">- scrollViewDidEndDragging:willDecelerate:</td>
    <td class="tg-yw4l">Yes</td>
    <td class="tg-yw4l">Yes</td>
  </tr>
  <tr>
    <td class="tg-yw4l">- scrollViewShouldScrollToTop:</td>
    <td class="tg-yw4l">No</td>
    <td class="tg-yw4l">No</td>
  </tr>
  <tr>
    <td class="tg-yw4l">- scrollViewDidScrollToTop:</td>
    <td class="tg-yw4l">No</td>
    <td class="tg-yw4l">No</td>
  </tr>
  <tr>
    <td class="tg-yw4l">- scrollViewWillBeginDecelerating:</td>
    <td class="tg-yw4l">Yes</td>
    <td class="tg-yw4l">Yes</td>
  </tr>
  <tr>
    <td class="tg-yw4l">- scrollViewDidEndDecelerating:</td>
    <td class="tg-yw4l">Yes</td>
    <td class="tg-yw4l">Yes</td>
  </tr>
  <tr>
    <td class="tg-yw4l">- viewForZoomingInScrollView:</td>
    <td class="tg-yw4l">Yes</td>
    <td class="tg-yw4l">Yes</td>
  </tr>
  <tr>
    <td class="tg-yw4l">- scrollViewWillBeginZooming:withView:</td>
    <td class="tg-yw4l">Yes</td>
    <td class="tg-yw4l">Yes</td>
  </tr>
  <tr>
    <td class="tg-yw4l">- scrollViewDidEndZooming:withView:atScale:</td>
    <td class="tg-yw4l">Yes</td>
    <td class="tg-yw4l">Yes</td>
  </tr>
  <tr>
    <td class="tg-yw4l">- scrollViewDidZoom:</td>
    <td class="tg-yw4l">Yes</td>
    <td class="tg-yw4l">Yes</td>
  </tr>
  <tr>
    <td class="tg-yw4l">- scrollViewDidEndScrollingAnimation:</td>
    <td class="tg-yw4l">Yes</td>
    <td class="tg-yw4l">Yes</td>
  </tr>
  <tr>
    <td class="tg-yw4l">keyboardDismissMode</td>
    <td class="tg-yw4l">No</td>
    <td class="tg-yw4l">No</td>
  </tr>
</table>

## UIButton
The XAML-backed implementation of UIButton (using a XAML Image and a XAML TextBlock controls) was first published on [November 7,2016](https://github.com/Microsoft/WinObjC/releases/tag/0.2.161107) and here is the list of changes that came with this implementation.
It's also worth noting that the default behavior where a system type UIButton will be dimmed when pressed on iOS is not supported by the bridge (but this behavior can easily be implemented in your app).
<table class="tg">
  <tr>
    <th class="tg-yw4l">Feature</th>
    <th class="tg-yw4l">Previous Implementation</th>
    <th class="tg-yw4l">XAML-backed Implementation</th>
  </tr>
  <tr>
    <td class="tg-yw4l">adjustsImageWhenDisabled</td>
    <td class="tg-yw4l">No</td>
    <td class="tg-yw4l">No</td>
  </tr>
  <tr>
    <td class="tg-yw4l">adjustsImageWhenHighlighted</td>
    <td class="tg-yw4l">No</td>
    <td class="tg-yw4l">No</td>
  </tr>
  <tr>
    <td class="tg-yw4l">- attributedTitle:forState</td>
    <td class="tg-yw4l">No</td>
    <td class="tg-yw4l">No</td>
  </tr>
  <tr>
    <td class="tg-yw4l">- backgroundImageForState:</td>
    <td class="tg-yw4l">Yes</td>
    <td class="tg-yw4l">Yes</td>
  </tr>
  <tr>
    <td class="tg-yw4l">- backgroundRectForBounds:</td>
    <td class="tg-yw4l">No</td>
    <td class="tg-yw4l">No</td>
  </tr>
  <tr>
    <td class="tg-yw4l">buttonType</td>
    <td class="tg-yw4l">Yes</td>
    <td class="tg-yw4l"><b>No</b></td>
  </tr>
  <tr>
    <td class="tg-yw4l">+ buttonWithType:</td>
    <td class="tg-yw4l">Yes</td>
    <td class="tg-yw4l"><b>Caveat:</b> Type not fully supported</td>
  </tr>
  <tr>
    <td class="tg-yw4l">contentEdgeInsets</td>
    <td class="tg-yw4l">Yes</td>
    <td class="tg-yw4l">Yes</td>
  </tr>
  <tr>
    <td class="tg-yw4l">- contentRectForBounds:</td>
    <td class="tg-yw4l">Yes</td>
    <td class="tg-yw4l">Yes</td>
  </tr>
  <tr>
    <td class="tg-yw4l">currentAttributedTitle</td>
    <td class="tg-yw4l">No</td>
    <td class="tg-yw4l">No</td>
  </tr>
  <tr>
    <td class="tg-yw4l">currentBackgroundImage</td>
    <td class="tg-yw4l">Yes</td>
    <td class="tg-yw4l">Yes</td>
  </tr>
  <tr>
    <td class="tg-yw4l">currentImage</td>
    <td class="tg-yw4l">Yes</td>
    <td class="tg-yw4l">Yes</td>
  </tr>
  <tr>
    <td class="tg-yw4l">currentTitle</td>
    <td class="tg-yw4l">Yes</td>
    <td class="tg-yw4l">Yes</td>
  </tr>
  <tr>
    <td class="tg-yw4l">currentTitleColor</td>
    <td class="tg-yw4l">Yes</td>
    <td class="tg-yw4l">Yes</td>
  </tr>
  <tr>
    <td class="tg-yw4l">currentTitleShadowColor</td>
    <td class="tg-yw4l">No</td>
    <td class="tg-yw4l">No</td>
  </tr>
  <tr>
    <td class="tg-yw4l">font</td>
    <td class="tg-yw4l">Yes</td>
    <td class="tg-yw4l">Yes</td>
  </tr>
  <tr>
    <td class="tg-yw4l">imageEdgeInsets</td>
    <td class="tg-yw4l">Yes</td>
    <td class="tg-yw4l">Yes</td>
  </tr>
  <tr>
    <td class="tg-yw4l">- imageForState:</td>
    <td class="tg-yw4l">Yes</td>
    <td class="tg-yw4l">Yes</td>
  </tr>
  <tr>
    <td class="tg-yw4l">- imageRectForContentRect:</td>
    <td class="tg-yw4l">Yes</td>
    <td class="tg-yw4l">Yes</td>
  </tr>
  <tr>
    <td class="tg-yw4l">imageView</td>
    <td class="tg-yw4l">Yes</td>
    <td class="tg-yw4l"><b>Caveat:</b> Returns a mock UIImageView that proxies some common properties and selectors to the underlying Image</td>
  </tr>
  <tr>
    <td class="tg-yw4l">lineBreakMode</td>
    <td class="tg-yw4l">No</td>
    <td class="tg-yw4l">No</td>
  </tr>
  <tr>
    <td class="tg-yw4l">reversesTitleShadowWhenHighlighted</td>
    <td class="tg-yw4l">No</td>
    <td class="tg-yw4l">No</td>
  </tr>
  <tr>
    <td class="tg-yw4l">- setAttributedTitle:forState</td>
    <td class="tg-yw4l">No</td>
    <td class="tg-yw4l">No</td>
  </tr>
  <tr>
    <td class="tg-yw4l">- setBackgroundImage:forState</td>
    <td class="tg-yw4l">Yes</td>
    <td class="tg-yw4l">Yes</td>
  </tr>
  <tr>
    <td class="tg-yw4l">- setImage:forState:</td>
    <td class="tg-yw4l">Yes</td>
    <td class="tg-yw4l">Yes</td>
  </tr>
  <tr>
    <td class="tg-yw4l">- setTitle:forState:</td>
    <td class="tg-yw4l">Yes</td>
    <td class="tg-yw4l">Yes</td>
  </tr>
  <tr>
    <td class="tg-yw4l">- setTitleColor:forState:</td>
    <td class="tg-yw4l">Yes</td>
    <td class="tg-yw4l">Yes</td>
  </tr>
  <tr>
    <td class="tg-yw4l">- setTitleShadowColor:forState:</td>
    <td class="tg-yw4l">No</td>
    <td class="tg-yw4l">No</td>
  </tr>
  <tr>
    <td class="tg-yw4l">showsTouchWhenHighlighted</td>
    <td class="tg-yw4l">No</td>
    <td class="tg-yw4l">No</td>
  </tr>
  <tr>
    <td class="tg-yw4l">tintColor</td>
    <td class="tg-yw4l">No</td>
    <td class="tg-yw4l">No</td>
  </tr>
  <tr>
    <td class="tg-yw4l">- titleColorForState:</td>
    <td class="tg-yw4l">Yes</td>
    <td class="tg-yw4l">Yes</td>
  </tr>
  <tr>
    <td class="tg-yw4l">titleEdgeInsets</td>
    <td class="tg-yw4l">Yes</td>
    <td class="tg-yw4l">Yes</td>
  </tr>
  <tr>
    <td class="tg-yw4l">- titleForState:</td>
    <td class="tg-yw4l">Yes</td>
    <td class="tg-yw4l">Yes</td>
  </tr>
  <tr>
    <td class="tg-yw4l">titleLabel</td>
    <td class="tg-yw4l">Yes</td>
    <td class="tg-yw4l"><b>Caveat:</b> Returns a mock UILabel that proxies some common properties and selectors to the underlying TextBlock</td>
  </tr>
  <tr>
    <td class="tg-yw4l">- titleRectForContentRect:</td>
    <td class="tg-yw4l">Yes</td>
    <td class="tg-yw4l">Yes</td>
  </tr>
  <tr>
    <td class="tg-yw4l">- titleShadowColorForState:</td>
    <td class="tg-yw4l">No</td>
    <td class="tg-yw4l">No</td>
  </tr>
  <tr>
    <td class="tg-yw4l">titleShadowOffset</td>
    <td class="tg-yw4l">No</td>
    <td class="tg-yw4l">No</td>
  </tr>
  <tr>
    <td class="tg-yw4l">touchesBegan:withEvent:</td>
    <td class="tg-yw4l">Yes</td>
    <td class="tg-yw4l">Yes</td>
  </tr>
  <tr>
    <td class="tg-yw4l">touchesCancelled:withEvent:</td>
    <td class="tg-yw4l">Yes</td>
    <td class="tg-yw4l">Yes</td>
  </tr>
  <tr>
    <td class="tg-yw4l">touchesEnded:withEvent:</td>
    <td class="tg-yw4l">Yes</td>
    <td class="tg-yw4l">Yes</td>
  </tr>
  <tr>
    <td class="tg-yw4l">touchesMoved:withEvent:</td>
    <td class="tg-yw4l">Yes</td>
    <td class="tg-yw4l">Yes</td>
  </tr>
</table>