# Introduction

Journalisa is an application designed to keep a watchful eye on your daily activities to help you remember what you were working on when the time comes to fill-in timesheets. It runs in the background and starts at start-up with an icon visible in the system tray.

# Features

## Top-level window tracking

Journalisa will check what your top-level window is every 60 seconds, and makes a note with a timestamp. It will record the window title and command-line to help you work out what you were working with at the time.

## User activity enquiry

Every 30 minutes (you can change this in configuration) it will pop-up a notification asking you what you are working on. You can be as detailed or as high-level as you wish with your description, and Journalisa will store that information away with a time-stamp.

## Report on history

You can view a report of how long each day you spent, across Active Window titles, and activity entries.

# Technical

Journalisa is implemented in modern C# .NET using Avalonia with a Material UI. It stores it's data in a local sqlite database in %AppData%\Journalisa\.