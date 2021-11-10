# HOW TO WORK WITH SUBMODULES
## Clone
### Recursive Clone
- git clone --recurse-submodules -j8 git@github.com:hochschule-darmstadt/MetaAutoML.git
### Init Submodules after "normal" clone
- cd {MetaAutoML-Path}
- git submodule init
- git submodule update --init --recursive

## Pull submodules
- git pull --recurse-submodules


# HOW TO INTEGRATE
- Mit Issues arbeiten
    - in Meta-Repo erstellen
- Ziel in einem Projekt ist es, Änderungen möglichst effizient zu machen
- Master-Branch sollte deswegen IMMER lauffähig sein

Um dies zu erzielen ist unser Ansatz in sogenannten Feature-Branches zu arbeiten:
## Feature Branch
- Ein Feature-Branch bezieht sich auf ein Issue, welches gelöst werden soll
- Dieser Feature-Branch wird vom Master zunächst outgebrancht (engl. branch out)
- In diesem Branch können nun die ganzen Änderungen gemacht werden
- Bevor wir die Änderungen in den Master mergen können, müssen wir zunächst sicherstellen, dass diese Änderungen danach immer noch lauffähig wären:
##  Testing
- der zu mergende Feature-Branch bekommt zunächst den Master in sich gemergt, dadurch lässt sich auf diesem Branch die Lauffähigkeit überprüfen ohne Änderungen bisher auf dem Master gemacht zu haben
- Nach erfolgreicherer überprüfung kann ein Pull-Request erstellt werden:
## Pull-Request (PR)
- Ziel eines PR ist es, Codeänderungen vor dem Mergen zu reviewen und zu dokumentieren (PR kann mit Issue verlinkt werden)
- Ein PR sollte nur erstellt werden, wenn das Feature gelöst ist und das Ganze auf die Lauffähigkeit überprüft wurde
- Wenn eine andere Person den Feature-Branch gereviewt hat und danach das "Approval" gibt, kann der Branch in den Master gemergt werden