A main PC – it will run the control wallet, hold your ZEON and can be turned on and off 
without affecting the masternode. 

Masternode Server (VPS – the computer that will be online 24/7 and have Static IP) 
A unique IP address for your VPS (For security reasons, you’re are going 
to need a different IP for each masternode)



## Setup VPS Ubuntu 16.04 or 18.04

Login to your Vps ... 

git clone https://github.com/Pubfred/Zeon_Master_setup.git

cd Zeon_Master_setup

bash Zeon_Master_setup.sh

You will get this :
![Screenshot](https://github.com/Pubfred/Zeon_hex/blob/master/png/Mas_setup_1.png)




## Setup Your Windows Qt wallet 

Requirements for ZEON masternode:
1,000/3,000/5,000 ZEON

Download, unzip , launch and let synchronise ZEON QT wallet on your local PC.

For Windows 64 bit  
https://github.com/Pubfred/Zeon_hex/releases/download/v2.1.0.1/zeon_windows-x64-daemon_qt_64.zip

For Windows 32 bit  
https://github.com/Pubfred/Zeon_hex/releases/download/v2.1.0.1/zeon_windows-x32-daemon_qt_32.zip



To be continued ....
'<span style="color:blue">some *This is Blue italic.* text</span>'

```js
  import { Component } from '@angular/core';
  import { MovieService } from './services/movie.service';

  @Component({
    selector: 'app-root',
    templateUrl: './app.component.html',
    styleUrls: ['./app.component.css'],
    providers: [ MovieService ]
  })
  export class AppComponent {
    title = 'app works!';
  }
```
