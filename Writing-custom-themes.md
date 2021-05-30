Themes are written in the CSS language. The whole UI uses CSS variables for colors, so changing them should be easy. For example, this is the built-in `dark.css` theme:
```css
:root {
    --theme-name:   Dark;
    --theme-author: Yamka;
    
    --red:          linear-gradient(90deg, #f31c00, #eb3700);
    --red-trans:    #f31c0090;
    --yellow:       linear-gradient(90deg, #e2df0e, #bae718);
    --yellow-trans: #e2df0e90;
    --green:        linear-gradient(90deg, #2ac02a, #2ac075);
    --green-trans:  #2ac02a90;
    --rainbow-grad: linear-gradient(90deg, #fa1b1b, #fab31b);
    
    --background:       #131519;
    --background-trans: #131519af;
    --bg-2:             #1c1f25;
    --bg-3:             #20242b;

    --red-foreground:    #efefef;
    --yellow-foregound:  #242424;
    --green-foreground:  #efefef;
    --foreground:        #dbdbdb;
    --foreground-1:      #a7a7a7;
    --foreground-2:      #979797;

    --shadow:        0 0 8px #11111167;

    --darken-icon: 0%;
}
```

Let's explain some of the variables:
  - `theme-name` and `theme-author`: fill in whatever you want! It'll show up in the UI.
  - `red`, `yellow`, `green`: any color or gradient that are assumed to be the corresponding color
  - `red-trans`, `yellow-trans`, `green-trans`: translucent versions of the corresponding colors. It's very important that they're a color, not a gradient.
  - `rainbow-grad`: the red-to-orange Yamka brand gradient
  - `background`: primary background color
  - `background-trans`: translucent version of the primary background color
  - `bg-2`, `bg-3`: secondary and tertiary background colors
  - `red-foreground`, `yellow-foregound`, `green-foreground`: the color used for text rendered on top of the corresponding color as background
  - `foreground`, `foreground-1`, `foreground-2`: primary, secondary and tertiary background colors
  - `shadow`: shadow used around UI elements
  - `darken-icon`: by how much should white icons in the UI be darkened?

To load the theme, save it in a `.css` file wherever, then go to User Settings -> Appearance -> Load custom theme