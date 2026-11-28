<!--
Open with a paragraph of context before naming any change: what existed before, what was missing or wrong, and what this pull request does about it.
-->



---

<!--
One bolded block per change, with the files it touches in parentheses and one idea per bullet. When the pull request spans layers, group the blocks under headers such as ### Domain, ### API or ### Web.
-->

**Name of the change** (`path/to/files`)
-

---

<!--
Close in prose, not a checklist: how you verified it (tests, what you checked by hand) and what is left for another pull request. End with the issue it closes, for example "Closes #12".
-->



<!--
A full example:

Notes could be shared with a group, but nothing told the person what was about to leave their machine before it happened. This pull request adds a summary step to the share dialog, so nothing is shared until the person confirms it.

---

**Share summary** (`share/summary-step.tsx`)
- Lists the notes about to be shared, the group and the end date, if there is one.
- Nothing is sent until "Share" is pressed; closing the dialog keeps everything as it was.

---

The tests pass, with four new cases for the summary. I shared two notes from one account and checked they show up for another one, and that closing the dialog shares nothing. Sharing whole folders follows in its own pull request. Closes #12.
-->
