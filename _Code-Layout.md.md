Kui allows you to divide your code into **commands that produce resources** versus **view-decorating logic**. This can lead to better code quality, and also allows the two aspects of logic to be hosted by different plugins. This section covers where to register your new commands and views.


|   | Commands that Produce Resources | View Decorations |
|:--:|:------------------------------------:|:-----------:|
| Step 1 | [Implement your command handler](https://github.com/IBM/kui/wiki/Commands#command-handler-and-response) in [src/]() | [Implement Mode or Badge Registartion](https://github.com/IBM/kui/wiki/Views:-Decorating-Existing-TopNavSidecars#mode-registration) in [src/]() |
| Step 2 | [Route and register your command](https://github.com/IBM/kui/wiki/Commands#command-routing-and-registration) in [plugin.ts]() | Put your registration in [preload.ts]() |
| Step 3| Run `npm start` from top-level to re-comile the command tree | 