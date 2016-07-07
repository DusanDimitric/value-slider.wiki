# Value-Slider

## Usage
See the [demos](https://github.com/DusanDimitric/value-slider/tree/master/demos).

## Options

```javascript
var options = {
	element: $('value-slider'), // The <input> element around which to create the widget.
	value: 100, 			/* Value of the widget or value of the right handle if it's a range slider. 
							   You can also specify widget's value as the <input> element's argument (<input value="30" for example). */
	minValue: 50, 			// Widget's minimum value (the default is 0).
	maxValue: 300, 			// Widget's maximum value (the default is 100).
	step: 10,  				/* Widget's value step (the defualt is 1).
							   Slider's range (maxValue - minValue) must be divisible by step value without a remainder. */
	vertical: true,			// Makes the widget vertical.
	height: '300px',		// Specifies the height of the widget (only works in vertical mode).
	showMouseAt: true,		// Enables the overlay which shows the mouse position while it hovers over the widget. You can't use this with range sliders or vertical sliders.
	showBuffer: true,		// Shows a buffer display. You can't use this with range sliders or vertical sliders.
	buffered: 55,			// Sets the buffer's initial value in percents (0.0 - 1.0).
	range: {				// Initialize the widget in "range" mode. Use this option if you want to specify a range using this widget.
		leftValue: 150,		// Value of the left handle.
		rightValue: 250		// Value of the right handle, overwrites the value option if both are specified.
		
	},
	showTooltip: false,		// Hides the tooltip (it's visible by defualt, you don't have to include this option if you want it displayed).
	invertTooltip: true,	// Inverts the tooltip's position (for example if the tooltip is below the slider by default, this option will put it to the top).
	tooltipLabel: function(leftValue, rightValue) {	// Allows you to format the tooltip text.
		return 'L: ' + leftValue + ', R: ' + rightValue;
	}
}
```

## Methods
```javascript
.setPercent(0.3)    // Sets the widget value in percents. Takes one floating point number argument (0.00 - 1.00)
				    // If it's a range slider (with 2 handles) it sets the value of the right handle.
```

```javascript
.setValue(160)	// Sets the widget value. Takes one number argument which should be between slider's min and max limits.
				// If it's a range slider (with 2 handles) it sets the value of the right handle.
```

```javascript
.setRightPercent(0.66) // Sets the widget's right value in percents (0.00 - 1.00).
```

```javascript
.setLeftPercent(0.33) // Sets the widget's left value in percents (0.00 - 1.00).
```

```javascript
.setRightValue(255) // Sets the right value 
```
```javascript
.setLeftValue(650) // Sets the left value 
```

```javascript
.getValue() // Returns widget's value. If there are 2 handles (if it's a range slider) it returns the right value.
```

```javascript
.getRightValue() // Returns widget's right value.
```

```javascript
.getLeftValue() // Returns widget's left value.
```

```javascript
.setBufferPercent() // Sets how much of the resource (video, audio..) is buffered. Just a visual, it has no functionality.
```

```javascript
.hide() // Hides the widget but the widget still takes its space.
```

```javascript
.show() // Shows the widget after it has been hidden by .hide().
```

```javascript
.remove()  // Hides the widget and frees up the space it was taking in the document.
```

```javascript
.display('block') // Takes in one argument which is a CSS display property value, i.e: 'block', 'inline-block'... 
				  // It is meant to display the widget after it has been removed by .remove(). 
				  // If no arguments are supplied, the default display value is 'block'.
```

## CSS Styling Guide:

```css
.value-slider or .value-slider-vertical
```
The entire slider. You can change or add CSS margins here to easily position your element on your page.

```css
.value-slider-body
```
Contains all slider parts that are not related to the tooltip.

```css
.slider-value
```
The part of the widget which represents the selected value or range. It's usually the colored part.

```css
.slider-handle-right
```
Handle at the far right of the .slider-value `<div>`.

```css
.slider-handle-left
```
Handle at the far left of the .slider-value `<div>`.

```css
.slider-mouseat
```
This layer helps us see where the mouse is hovering over on our widget.

```css
.slider-buffered
```
For example - shows how much of the video is buffered.

```css
.value-slider-tooltip
```
The entire tooltip. Useful for moving it around in CSS.

```css
.tooltip-body
```
The tooltip's "body", where the text is.

```css
.arrow-left, .arrow-right, .arrow-up, .arrow-down
```
Tooltip arrows, change their border-color CSS properties to change their color.