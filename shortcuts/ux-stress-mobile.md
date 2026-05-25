# /ux-stress-mobile

**When to use:** Responsive check after layout changes.

---

Resize the browser to mobile dimensions (390x844) and run one full persona end-to-end on the web app in the current tab.

Note every layout break, tap-target issue (anything under ~44px), overflow (especially horizontal scroll, which is almost always a bug), modal trap, keyboard-shortcut reliance that doesn't translate to touch, premature scroll, fixed-position element covering content, title or hero cropping at viewport edges, and slow loading state.

When done, ALWAYS restore the desktop window size you started with (or 1372x881 if unknown). Verify with a screenshot that the restore actually took effect — some browsers ignore programmatic resize after navigation. If it didn't, surface that as a finding too.

End with a fix prompt in a markdown code block focused on responsive issues only.
