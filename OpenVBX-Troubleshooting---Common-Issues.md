# Troubleshooting Guide/Common Issues

Below are some of the common known issues with OpenVBX and how to handle them. If the steps below don't help please open a ticket in the [GitHub Issue Tracker](https://github.com/twilio/OpenVBX/issues) or the [GetStatisfaction Forums](http://getstatisfaction.com/openvbx).

## Install Warns That the `.htaccess` File is Missing

This can happen during FTP upload if you can't see hidden files on the host OS or if hidden files are not transferred by the FTP application used.

This is easy to fix: There is a file distributed with OpenVBX named `htaccess_dist` that is a copy of the `.htaccess` file. Copy this file and rename it to `.htaccess` (the leading period is required here) to correct the problem.

## Cannot Delete Flow

OpenVBX uses HTTP PUT & DELETE in a few places. Some web hosts don't support HTTP PUT & DELETE. If other operations are functioning correctly then this is most likely the issue. We're working on removing this dependency in an upcoming update. Please open a thread on [Get Satisfaction](http://getsatisfaction.com/openvbx) to let us know what web host you are using so that we can keep tabs on where we should expect issues with the current version of OpenVBX.


## "Application Not Found" when using the Browser Phone

Check your Application settings in your Twilio Account portal. Go to your [Twilio Account portal](http://www.twilio.com/login), then Click on Apps. There you should see an application beginning with OpenVBX, followed by a string of random numbers. This is the application used to control the Browser Phone's callback urls. 

Click on the application's name. Here you will see the Voice and SMS Urls for the application. If either of the Voice Urls are empty then return to the OpenVBX admin, click on the Settings Navigation menu item, then on the Twilio Account tab. Click on Update at the bottom of the form and OpenVBX will update the Urls in your Twilio Account.

Return to the Twilio Account portal and confirm that the Voice Urls for the OpenVBX Application are filled in.

Do not worry if the SMS urls are empty. The Browser Phone does not use SMS and these Urls should be left empty.


## "Unknown Error: 0"

This is a communication error with Twilio. Check your Sid & Token in your settings to make sure that they are correct.

Better error messages are being worked on for the 1.2 release.


## Message receipt times are incorrect

Unfortunately this is a regression in Version 1.1.x from when the Time Zone picker was introduced. The time is being incorrectly parsed as UTC time so that the time conversion to your local time is off. This can be corrected by manually editing a couple of files.

Edit `OpenVBX/controllers/messages/inbox.php` and replace lines 276 & 277 with the following:

	$date_recorded = date('Y-M-d\TH:i:s+00:00', strtotime($item->created));
	$date_updated = date('Y-M-d\TH:i:s+00:00', strtotime($item->updated));

And then in `OpenVBX/controllers/details.php` replace lines 343 & 344 with:

	'received_time' => date('Y-M-d\TH:i:s+00:00', strtotime($message->created)),
	'last_updated' => date('Y-M-d\TH:i:s+00:00', strtotime($message->updated)),

This will get the times correctly normalized to your time zone. This is based on you running the latest code, 1.1.3, so previous versions may have the above code on different line numbers.


## "The Phone Client is not available." on OpenVBX < 1.0.5

If you get the error 

> "The Phone Client is not available. Please check to make sure that you have Flash installed and that there are no Flash Blocking plugins enabled." 

and you're running OpenVBX 1.0 - 1.0.4 then you need to upgrade your install to version 1.0.5 or higher.

When OpenVBX initially shipped there were issues that forced a different address for the SSL hosted version of the JS file. That file location has been deprecated and removed.