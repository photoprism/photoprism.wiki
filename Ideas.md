Collection of general links, ideas and feedback. Only keep what is relevant. 

> In any process, obsessing about the wait times will yield greater improvements than practically anything else, for longer than you might think. Automation, simplification, etc. are implementation details of that obsession.<br>— <cite>Dan North</cite>

## Categories ##
+ [[Inbox]] - clipboard for unsorted correspondence
+ [[Related]] - related / similar apps and services
+ [[Love]] - what users love about this project
+ [[Concerns]] - list of user concerns
+ [[Research]] - list of research papers and projects
+ [[Security]] - finding and avoiding vulnerabilities
+ [[Privacy]] - data protection, privacy and the cloud

## Social Media ##
- [PhotoPrism on Reddit /r/golang](https://www.reddit.com/r/golang/comments/9nwjpf/photoprism_personal_photo_management_powered_by/)
- [PhotoPrism on Reddit /r/selfhosted](https://www.reddit.com/r/selfhosted/comments/9op2kn/photoprism_new_selfhosted_free_software_photo/)
- [PhotoPrism on Hacker News](https://news.ycombinator.com/item?id=18211972)

## Going Fast ##
- [Feel free to think ahead](https://twitter.com/jbrains/status/1064212803542818816), just don't code ahead. But also, don't feel the need to decide so many details ahead. Learn enough to get started and build only what you need.
- [John Cutler about on intuition traps/patterns in software development and going faster]( https://docs.google.com/document/d/1oNIcstoV0wbEeOBITIG5XP1lbbugaNj7AfoIe0zI7Ss/edit) - So many things in software development “make sense” on the surface. They are intuitive. They jive with our preconceived notions of how the world should work. But when we look closer at our practices, we discover that often what makes sense in theory falls apart in practice.

## General Inspiration ##
- [Sherwood Botsford: Outline of what a good photo management package should do](https://softwarerecs.stackexchange.com/questions/47756/digital-asset-management-for-photography)
- [Colorimetry](https://git.matthiasloibl.com/archive/colorimetry/src/branch/develop) is a web app with a slick & simple interface. It automagically organizes your personal photos. Developed by [Matthias Loibl](https://matthiasloibl.com/) in Go!
- [PhotoFloat](https://github.com/pR0Ps/PhotoFloat) - A Web 2.0 Photo Gallery based on Static JSON & Dynamic Javascript. It provides a web interface that mimics the existing folder structure the photos are in on disk.
- Really nice. If you're interested in adding streaming/file encryption/decryption there lots of good existing Go projects.
If using passwords to encrypt things I recommend you copy the "decrypto" AES-CTR + HMAC + scrypt password strengthening implementation found in https://github.com/sselph/drive/tree/master/src/dcrypto.
If you want to have client-side keys for a mobile/web app then you could use https://github.com/Xeoncross/go-aesctr-with-hmac + a Javascript version (https://stackoverflow.com/questions/36909746/aes-ctr-encrypt-in-cryptojs-and-decrypt-in-go-lang)
- I wish this was integrated into Digikam https://www.digikam.org
- Does it do videos to? Might be the perfect way to manage my meme collection
- Any ability to add likes/comments? Would love to share photos with my family but they don’t have any way to like photos in lychee.
- We can use Webassembly for performance improvements / faster upload.
- [ETH Zürich: Department of Computer Science](https://www.inf.ethz.ch/news-and-events/spotlights/nwirth_80.html) - Niklaus Wirth and the art of simplicity