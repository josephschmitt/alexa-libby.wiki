The Interaction Model section of the Alexa Skill Dashboard seems to be slightly in transition.

Initially, it was a page similar to the rest of the Skill Dashboard that contained 2 giant textfield areas: one for the intent schema which maps intents to intent slots, and one for sample utterances which tells Alexa how to parse the user's query.

However, they now have this extra bit of UI called the Skill Builder, which is currently in beta, and only seems to work for the Interaction Model. It's a completely different and much more impressive UI that lets you experiment with a lot more features, such as dialogs. This project doesn't use any of these features (yet), so it's ok to stick to the old UI. However it seems like Amazon, as they work on this, introduce bugs into the old interaction model UI that keeps you from being able to test your skill in the Dashboard.

So, if you get a bug when trying to test the skill in the Voice Simulator that says "Error: There was a failure invoking your skill with text input, please try again.", then go ahead and try using the Skill Builder Beta, which it seems alleviates the issue.