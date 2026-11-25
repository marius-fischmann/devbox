# devbox
# Overview 
devbox/
│
├── ansible.cfg
├── inventory/
│   └── localhost.yml
│
├── playbook.yml
│
├── group_vars/
│   └── all.yml
│
├── roles/
│   ├── base/
│   │   └── tasks/main.yml
│   │
│   ├── git/
│   │   └── tasks/main.yml
│   │
│   ├── shell/
│   │   └── tasks/main.yml
│   │
│   ├── development/
│   │   └── tasks/main.yml
│   │
│   ├── python/
│   │   └── tasks/main.yml
│   │
│   ├── nodejs/
│   │   └── tasks/main.yml
│   │
│   ├── docker/
│   │   └── tasks/main.yml
│   │
│   └── editors/
│       └── tasks/main.yml
│
├── dotfiles/
│   ├── bashrc
│   ├── gitconfig
│   └── aliases
│
├── files/
│
└── README.md

# Setup

## 1. WSL mit Ubuntu einrichten (Windows, PowerShell als Administrator)

```powershell
wsl --install -d Ubuntu
```

Nach dem Neustart den Benutzer und das Passwort für Ubuntu anlegen.

## 2. systemd in WSL aktivieren (Ubuntu-Terminal)

Das Docker-Setup nutzt systemd. Ohne diesen Schritt schlägt die Docker-Rolle fehl.

```bash
echo -e "[boot]\nsystemd=true" | sudo tee /etc/wsl.conf
```

Danach WSL einmal komplett beenden, damit die Änderung greift:

- **Aus PowerShell (Windows):** `wsl --shutdown`
- **Aus dem VS-Code-Terminal (WSL):** `wsl.exe --shutdown`. Das funktioniert, solange Windows-Interop aktiv ist (Standard). Der Befehl `wsl` ohne `.exe` ist im Linux-Terminal nicht verfügbar.

Danach VS Code schließen, neu öffnen und wieder mit WSL verbinden.

## 3. Ansible und Git installieren (Ubuntu-Terminal)

```bash
sudo apt update && sudo apt install -y ansible-core git
```

## 4. Repository klonen und Playbook ausführen

```bash
git clone https://github.com/marius-fischmann/devbox.git ~/devbox
cd ~/devbox
# group_vars/all.yml anpassen (git_user_name, git_user_email)
ansible-playbook playbook.yml --ask-become-pass
```

Das Playbook installiert alle Pakete, Dotfiles, Python-/Node.js-Tools, Docker und Editoren. Nach dem Lauf Ubuntu einmal neu öffnen, damit die Gruppenzugehörigkeit für Docker und die Shell-Konfiguration greifen.
