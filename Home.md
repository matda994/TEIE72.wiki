Welcome to the TEIE72 wiki! 

I thought it might be convenient to keep post information regarding the project on this Wiki rather than on Slack. 

# Working With LaTex

## Setting Up LaTex Project Environment
To get started, you need to install the software needed to write and compile the LaTex code. After that you need to install a text editor for creating and editing LaTex projects.

### Installing Mactex or BasicTex with Homebrew and MikTex
* Visit http://www.tug.org/mactex/index.html and instal either MacTex (ca 5 GB) or BasicTex (much smaller). MacTex contains all of the packages that you will have to use. BasicTex lacks support for several of the packages.
* If you decide to install BasicTex. Install Homebrew and MikTex according to instructions on https://miktex.org/howto/install-miktex-mac.

I first tried to make it work with BasicTex. It required me to install a lot of the packages manually, which became to difficult when some packages were nestled. I think this it's not supposed to work this way and suspect that Homebrew and MikTex didn't work correctly for me. From what I understand, they should automatically install all the necessary packages when you need them instantly. It might be a good idea to try BasicTex first and then upgrade with MacTex if you have the same problem.

### Installing TexMaker
Visit http://www.xm1math.net/texmaker/ and install TexMaker.

## TexMaker Hacks
* To be able to write a text in Swedish with åäö you need to have the right encoding. There might be a build error if you have the wrong setting for your editor. This can be changed manually via going to Options-->Configure-->Editor in the menu and changing the font encoding to ISO-8859-1. I know that we have different operating systems on our computers and hope that there wont be a mismatch problem when we share the .tex-file.
