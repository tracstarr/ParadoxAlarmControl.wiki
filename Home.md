## Introduction
The ParadoxAlarmControl project was initially developed to allow me the ability to use the alarm sensors already in my home as part of my SmartThings home automation system. That being said, I've tried to make it generic and will improve on this. 

## Background
Paradox Alarm systems have a network connected (LAN/WAN) module called the IP150 (also an older IP100 - but totally untested). It allows control of your alarm as well as status of each zone and partition via a simple web interface. There is also a software "api", but it's not publicly available - nor have I found anyone that knows anything about it. 

As a result, with this project I've gone about accessing the system through the web front end. It's fairly simple in that I use Selenium and PhantomJS to essentially browse the web portal and control it through code. I read from the javascript variables to obtain status and information about the system. I've been able to read through their javascript code to obtain (most) of the information I needed to understand the data returned. However, I must caution not everything is tested (especially alarm states and trouble states). 

On top of this I've add some simple restful services to control the system. Since my goal was to control via SmartThings, I've tied in some direct webhooks that talk directly to a SmartThings app. 

## Web Services Setup/Installation 

soon

## SmartThings Setup/Installation

soon