<img src="https://github.com/user-attachments/assets/5b87aa95-7771-4d15-b542-e2f2de8e8794" />

Welcome to the FloatingOffset wiki!

## What is this package?

By default, Unity can handle ~20km by 20km game worlds without running into floating point precision limitations.

This package extends the possible world size to ~`2.114e+35` light years. The known universe is only `4.651e+10` light years (as of writing this README)

This is currently the only open-source Unity package that can do this while maintaining full server authority. It is also compatible with client-side prediction, but you may need to adjust your CSP scripts.

## What's different about this package?

At the time of writing, this package is the only open source origin-shifting/world rebasing solution that supports *full server authority* in a multiplayer environment. Other solutions generally require client-side authority and physics (by storing offsets client-side), but this package uses a fast server-side neighborhood clustering algorithm to ensure all players that can interact exist in the same scene on the server. If you want to learn more, the main `Process` loop in `OffsetProcessor` contains the bulk of the implementation.

### Is this package fast enough for my game? I want to host my small friend group of 2000 people on one world on my server.

Read more under [[Benchmarks]]

### You use a lot of particular words, what does everything mean?

Check out the [[Glossary]]

### I want to contribute, how should I do this?

Coming soon!

### Are there any video tutorials explaining how to use this package?

Coming soon!
