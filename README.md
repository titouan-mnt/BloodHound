# 🐕‍🦺 BloodHound

Bloodhound est le projet Epitech du module de cybersecurité de PGE3. Il introduit aux différents outils de pentest de l'Active Directory, notamment l'outil principal appellé `BloodHound`, utilisé tout au long du projet.

Notre groupe peut être suivi depuis [`bloodhound.cyber.epitest.eu`](https://bloodhound.cyber.epitest.eu), juste [ici](https://bloodhound.cyber.epitest.eu/teams/1207).

N.B: L'entièreté de nos rapports sont écrits en anglais, pour plus de clareté avec les termes de sécurité opérationnelle utilisés au cours de ce projet.

## Initial reconnaissance

Beaucoup de nos rapports écrits prennent pour base la reconnaissance initiale qui a été faite avec les identifiants donnés par le sujet. Celle-ci est détaillée dans le fichier [Initial reconnaissance](Initial%20reconnaissance.md) pour éviter les répétitions entre les rapports.
Aucune information sensible n'y est trouvée, elle pose simplement les bases de ce qui constitue l'AD que nous sommes censés attaquer.

## Main track

1. [Catastrophic failure](Flags/Catastrophic%20failure.md) *(Easy)*  
    -> [Rise of the machines](Flags/Rise%20of%20the%20machines.md) *(Medium)*  
	-> [Shadowy technique](Flags/Shadowy%20technique.md) *(Hard)*
2. [Baton passer](Flags/Baton%20passer.md) *(Medium)*
3. Divine french fries *(Hard)*
4. ?????
5. ?????
6. ?????
7. ?????

## Side tracks

-  [Dangerous services](Flags/Dangerous%20services.md) *(Easy)*  
	-> [Service changer](Flags/Service%20changer.md) *(Medium)*
-  [A verbose description](Flags/A%20verbose%20description.md) *(Easy)*  
	-> [That's not my password](Flags/That's%20not%20my%20password.md) *(Easy)*
-  [Reversable encryption](Flags/Reversable%20encryption.md) *(Easy)*
-  [No preauth neeeded](Flags/No%20preauth%20needed.md) *(Easy)*
-  [Instructions unclear](Flags/Instructions%20unclear.md) *(Easy)*
-  Dark kerberos magic *(Insane)*

## Explanatory legend

🔑 : Credentials
🛠️ : Pentesting tool
🔍 : To investigate
✅ : Flag found

## Real-world impact on an organization

The vulnerabilities exploited in this report all lead to the same outcome: the compromise of privileged accounts on Active Directory. In real-world conditions, this vulnerabilities can lead to different issues, it can allow an attacker to exfiltrate confidential data or maintain hidden access to the system over time, even after the initial vulnerability has been fixed

**Warning.** Reproducing the techniques shown in this report, in real-world without authorization is illegal. It can cause serious damage to the targeted organizations (financial loss, data leaks, business disruption) and expose the attacker to severe legal penalties (fines, imprisonment). These techniques must only be used in a legal, authorized context (penetration test under contract, CTF, training lab ...).
