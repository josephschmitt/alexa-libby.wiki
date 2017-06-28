To create the skill so that it shows up in your Alexa app and so it's recognized by your devices, head on over to [Alexa skills kit development console](https://developer.amazon.com/edw/home.html) and add a new skill by following these steps:

1. **Skill Information**: Fill in the basic skill information however you choose. If you're feeling
uncreative, you can put `alexa-libby` for the name, and `libby` for the _Invocation
Name_.
2. **Interaction Model**: There are two ways to do this. The first way is to use the new Skill
Builder. Once you have it loaded, click on Code Editor, click on the area titled "Drag and drop your
.json file", and choose the `interaction_model/skill_builder.json` file. Click Save Model, then
Build Model. If for some reason the Skill Builder beta doesn't work, then you can try it the old
way. In the Intent Schema field, copy the contents of the `interaction_model/intent_schema.json`
file and paste them in. Then in the Sample Utterances field, copy the contents of
`interaction_model/sample_utterances.txt` and paste those in. Make sure to Save your changes.
3. **Configuration**: Set the Service Endpoint Type to AWS Lambda ARN, and choose your region. Now
comes the time to grab the ARN from the previous step that you hopefully either wrote down or kept
open in a different tab or browser window.
4. **Test**: Make sure the toggle at the top is Enabled. You should now be able to test to make sure
everything's working. Scroll down to the Service Simulator and in the Enter Utterance field, try
asking Libby one of the phrases from up top, like "is The Dark Knight on the list". If everything's
working correctly, you should see data get filled in on both the Request and Response boxes. If you
do, then you're pretty much done and all set.
5. **Publishing Information**: This isn't necessary, but it helps the skill look nice in your Alexa
app. You can fill in as much of the metadata as you like, but the one I'd really recommend is
uploading an icon. An icon is included in this project and should work well for the 108x108 small
icon slot.