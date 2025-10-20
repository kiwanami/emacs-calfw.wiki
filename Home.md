Welcome to the emacs-calfw wiki!

Below is a list of answers to common questions:

* Add week number to calendar title:

As suggested in [#137](https://github.com/kiwanami/emacs-calfw/issues/137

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