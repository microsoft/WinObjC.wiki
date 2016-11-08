#Status of the migration of UIKit controls to XAML [Page in progress...]
We announced back in [July](https://github.com/Microsoft/WinObjC/issues/654) that part of our new UIKit approach included re-implementing the UIKit controls to have them backed by XAML controls. So far, we migrated [UITextField](##UITextField), [UISlider](##UISlider), [UIActivityIndicatorView](##UIActivityIndicatorView), UIScrollView and UIButton. We created issues on GitHub when publishing some of these changes but we also wanted to share here a full status of what has been done so far and what's coming next.

##UITextField
The XAML-backed implementation of UITextField (using XAML Textbox and PasswordBox controls) was first released on [May 5, 2016](https://github.com/Microsoft/WinObjC/releases/tag/0.1.160505) and you can find more details about what methods and properties are supported with this implementation [here](https://github.com/Microsoft/WinObjC/issues/483).

##UISlider
The XAML-backed implementation of UISlider (using a XAML Slider) was first released on [July 5, 2016](https://github.com/Microsoft/WinObjC/releases/tag/0.1.160715) and here's the list of changes that came with this new implementation:
<table class="tg">
  <tr>
    <th class="tg-yw4l">Feature</th>
    <th class="tg-yw4l">Initial Implementation</th>
    <th class="tg-yw4l">Xaml-backed Implementation</th>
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

##UIActivityIndicatorView
The XAML-backed implementation of UIActivityIndicatorView (using a XAML Progress Ring) was first released on [July 5, 2016](https://github.com/Microsoft/WinObjC/releases/tag/0.1.160715) and here's the list of changes that came with this new implementation:
<table class="tg">
  <tr>
    <th class="tg-yw4l">Feature</th>
    <th class="tg-yw4l">Initial Implementation</th>
    <th class="tg-yw4l">Xaml-backed Implementation</th>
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

##UIScrollView
The XAML-backed implementation of UIScrollView (using a XAML ScrollViewer control) was first published on [September 6, 2016](https://github.com/Microsoft/WinObjC/releases/tag/0.1.160906) and you can find more details about what methods and properties are supported with this implementation [here](https://github.com/Microsoft/WinObjC/issues/971).

##UIButton
The XAML-backed implementation of UIButton (using a XAML Image and a XAML TextBlock controls) was first published on [November 7,2016](https://github.com/Microsoft/WinObjC/releases/tag/0.2.161107) and you can find more details about what methods and properties are supported with this implementation [here](https://github.com/Microsoft/WinObjC/issues/1331).