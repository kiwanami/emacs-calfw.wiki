Welcome to the emacs-calfw wiki!

## Configurations

## Customizations
Below is a list of answers to common questions/cutomizations in `calfw`:

### Add week number to calendar title:

As suggested in [#137](https://github.com/kiwanami/emacs-calfw/issues/137)

```lisp
(advice-add
 #'calfw-render-title-period
 :around
 (lambda (oldfn begin-date end-date)
   (format "%s / Week %2d"
           (funcall oldfn begin-date end-date)
           (car
            (calendar-iso-from-absolute
             (calendar-absolute-from-gregorian
              begin-date))))))
```

### Ellipses mis-align grid

The default ellipses in Emacs is a single unicode character `…`, when it can be displayed. In true monospaced fonts, this would occupy a single character width and the calfw grid should still be aligned. However, in some fonts the width of this character might be different. In such cases, you may want to change the ellipses to ASCII characters. Using for example:

```
(setq truncate-string-ellipsis "...")
```

which would change string truncation in all of Emacs. You may also change it locally in the calendar buffer (using `setq-local` inside `calfw-calendar-mode-hook`).




