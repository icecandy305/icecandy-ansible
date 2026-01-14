# icecandy-ansible

個人環境整備用のplaybookを整備していく

* docker環境の整備
```
cd docker

# 1. シンタックスチェックのみ
ansible-playbook -i inventory.yml docker_install.yml --syntax-check

# 2. Dry-run（変更なしで動作確認）
ansible-playbook -i inventory.yml docker_install.yml -K --check

# 3. Dry-run + 差分表示（何がインストールされるか詳細確認）
ansible-playbook -i inventory.yml docker_install.yml --check --diff
```
