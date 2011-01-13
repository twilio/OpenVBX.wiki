The code has not been written, but I can point you to what you need to change. Take a look at this line:

[[http://github.com/twilio/OpenVBX/blob/master/plugins/standard/applets/dial/twiml.php#L123]]

In the addDial you need to specify the 'callerId' parameter, like this:

*$dial = $response->addDial(array('action' => current_url(), 'callerId' => '**XXXXXXXXXX**'));*

where **XXXXXXXXXX** is the callerId you want to use.

It is a bit of a hack, but it should work for what you want.