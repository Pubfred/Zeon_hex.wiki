### ## **## FAQ 1: On the client, I get an error** Failed to start masternode. Error: Could not allocate vin!?

The 'vin' is the 5000 $EXCL collateral. You need that to successfully register your masternode. If you get this error, you'll have to double check the payment, the masternode configuration (on the client). You could also check for locked inputs.


Check your (client) wallet isn't locked
You will get this errror if your (client) wallet is locked, so first check that's not the case.

If so, you'll need to briefly unlock it to be able to register your masternodes. After registering, you can lock the wallet again (and even close the client and the pc).

Double-check your payments
If your wallet is not locked, lets go on and double check the payment.

- Click 'Help', 'Debug window', 'console' to open the console window;
- enter `masternode outputs` on the client. 
That should give you a list of all the valid payments your client can find in its wallet. You should see an entry for each masternode.

If any of your payments is missing from the output, go to FAQ 2 ("I deposited 5000 EXCL, but it doesn't show up in masternode outputs").

If the transaction is there, lets go on.

Check the masternode configuration
Lets, lets double-check the masternode registration on the client.

Open the 'Masternodes' menu (left)
Select your masternode and click 'Edit'. If this doesn't work: this is a bug in the software, open masternode.conf instead (see FAQ 4).
Check the transaction ID and index (last two values, both in the UI and in the file). They should be identical to the masternode outputs we just saw. The transaction ID should not have any suffix like -000 or -001 (some block explorers add that).
If the transaction id an index are correct, lets try one last resort:

Check for locked masternode collateral
TODO: This was copied from a ChainCoin article and has not been confirmed to work for EXCL yet.

When a masternode is started from the client, its 5000 EXCL collateral is locked to prevent it from spending. So maybe the collateral for your masternode got locked while it shouldn't be. To fix this:

Enable coin control features:
Click 'Settings...' (menu), 'Options...', 'Display' (tab);
Check 'Enable Coin Control features' checkbox;
Click 'OK;
Unlock the coins:
Open the 'Send' menu (left);
Click the 'Inputs...' button
Expand the masternode account by clicking the arrow/triangle on the left
Right-click the row with the lock icon and 5000 EXCL
Select 'unlock unspent' from the contextual menu
Close the Coin Control Inputs windows.
Now try to start your masternode again.

### FAQ 2: I deposited 5000 EXCL, but it doesn't show up in masternode outputs!
in this case:

the transaction was not confirmed yet (you'll have to wait at least 10 minutes), or
you didn't deposit the collateral in exacly one transaction, or
you didn't deposit exactly 5000 EXCL (maybe you forgot to add extra for the transaction fee?), or
you may have accidently spent some of the 5000 EXCL in another transaction (see next question).
you deposited the collateral to another account, not managed by this wallet.
In most cases, you can simply create a new account (in the same wallet) and transfer the coins again in one 5000 EXCL transaction. It may seem silly to transfer money within your own wallet, but we will need a valid blockchain transaction to use as a collateral for the masternode.

FAQ 3: On the masternode, I get the error Could not locate specified vin from possible list. Could not find suitable coins!
This means that masternode is polling the masternode list, looking for its own registration, but cannot find that yet.

To solve this:

Check that the masternodekeys match up (the masternode unique key (in itsexclusivecoin.conf) should be the same as its corresponding key on the client registration, look in the masternode screen or in the clients masternodes.conf;
Then start (register) the masternode from the client. Either with the start button on the masternode control screen or by running masternode start-alias {name} on the client. That will register the masternodekey and its 5000 payment with the network. The masternode should pick that up because it recognizes a (public) key in the list that matches its own masternodekey.
If it still doesn't, check the port forwarding on the server (masternode) side.
If all goes well, you should see a message Enabled! You may shut down the cold daemon in the masternodes' debug.log file. Also in that same log file, you should then see it ping the system to keep its registration alive. In a QT client, you will see that in the Exclusivecoin Network, your masternode will get an 'active (secs)' time other than '00m:00s', but that may take about 30 minutes to appear.

### FAQ 4: On the client, when i click 'edit' or 'remove' masternode, nothing happens!
This seems to be a bug in the client.

Best solution for now it to edit the masternodes.conf file manually.

This file will contain 1 line for each masternode configuration. Each line contains (separated by spaces) the name, IP address + port, masternodekey, transaction id and transaction index (ususally 0 or 1):

Masternode1 1.2.3.4:23230 MASTERNODEKEY1 transaction1 0
Masternode2 1.2.3.4:23232 MASTERNODEKEY2 transaction2 0
Masternode3 1.2.3.4:23234 MASTERNODEKEY3 transaction3 1
Masternode4 1.2.3.4:23236 MASTERNODEKEY4 transaction4 0
When you're done, save the file. Don't forget to restart the client: close it by clicking 'File', 'Exit' (else it might just minimize) and then reopen it.

FAQ 5: Can I get coins out of my masternode account?
Yes, but you'll have to be very careful not to touch the 5000 EXCL collateral. Crypto transactions are technically complex. So e.g. moving 95 coins from 5095 may also involve some coins from the "5000 part". And that will shut down your masternode because some of the 5000 coins were 'spent', even if there is enough left in the wallet. So when taking coins out of you masternode wallet, you will need to use Coin Control to exclude toe 5000 EXCL collateral from your transaction.

To enable Coin Control:

Click 'Settings...' (menu), 'Options...', 'Display' (tab);
Check 'Enable Coin Control features' checkbox;
Click 'OK'
Enable Coin Control features

In the 'Send' screen, you will now see Coin Control Features. Use the 'Inputs...' button to exclude your 5000 EXCL collateral from your transaction.

FAQ 6: My masternode stops running after one hour. Why?
If your masternode stops running after an hour, it probably wasn't running in the first place.

If the client tells you the masternode is 'running', it means that it was succesfully registered with the masternode list, but that doesn't guarantee the masternode itself is running. You might even receive masternode payments (see next question) but again, thats the result of a succesful registration, not a running masternode.

To check if you masternode is really running, follow the steps in #5 of the masternode installation guide above.

FAQ 7: I'm receiving masternode payouts. Does that prove my masternode is running?
No, it does not.

Curiously enough, you will recieve masternode payouts a soon as you register your masternode with the system from your local wallet, even if the masternode itself is not running. That will only last about an hour though, because if your masternode doesn't ping the system it's alive, it will be removed from the masternode list after one hour. It may seem like your masternode stopped running, but it probably was not running in the first place.

To check if you masternode is really running, follow the steps in #5 of the masternode installation guide above.

FAQ 8: How much EXCL will I get for running a masternode?
At the moment, there are about 100 masternodes. Block time is 1 minute, so you will recieve 1 masternode payout (0.5 EXCL) every 100 minutes. That's 7.2 EXCL per day or 2628 EXCL per year.

As an indication: with a EXCL price of 0.0002 BTC and a Bitcoin price of $ 2000, this would be about $ 1050 per year.

### FAQ 9: Can I run multiple masternodes on one server?
Yes, you can. But you should configure them to each have their own copy of the blockchain to work on, else they will modify the same files concurrently. You can each instance use it's own data directory by using the -datadir= parameter.

Also make sure you have enough memory, you'll need about 1GB for each masternode.

And finally, masternodes can share the same IP, but each masternode should be accessible by its own unique port. Use the -port=nnnnn parameter at startup or put port=nnnnn in the exclusivecoin.conf configuration file.

Other questions or errors?
Please let me know in a mail or the Slack-group (see below). We'll solve it together and I'll add all errors and solutions to this document.

Feedback
I tried to make this tutorial correct and complete. But to make it the best masternode installation guide of all, I will need your suggestions and feedback. So if you find any errors or have suggestions to make it better, please let me know!

I will install Disqus feedback on this website soon. Until then, just send me a mail: email

I'm also in the exclusivecoin slack group @relaxcl.

I spent about 3 days writing this manual. If you'd like to tip me, this is my EXCL tip jar: ESJjZy1WrdL4Hv5kunNm5FbDCp16DDS3zz.

Just make sure not to damage your EXCL collateral by tipping me (see FAQ 5, above). Be safe.