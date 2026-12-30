insert name here - Unity project
=================================

Unity Editor version: 6000.7.0f1 (or a newer 6000.x version)

Get the project (first time):
  git clone https://github.com/rhino428/insert-name-here.git
  Then in Unity Hub: Add > Add project from disk > pick the "insert name here" folder.

Push your changes:
  git add -A
  git commit -m "what you changed"
  git pull --rebase
  git push

Pull your friends' changes:
  git pull --rebase
  Then open the project in Unity.

Notes:
- Library, Temp, Logs and UserSettings are not in the repository. Unity makes them again.
- There is only one branch (main). Pull before you push to avoid conflicts.
- If git says there is a conflict, ask the person who pushed last to help.
