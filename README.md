# О проекте
Мой вспомогательный ansible-пакет для развёртывание программного обеспечения, которое я использую при публикации CI/CD.

# Как использовать
Пример использования в pipeline gitlab
 ```
 echo "Формируем архив с приложением...."
 tar -czvf "$CI_PROJECT_DIR/$PROJECT_NAME.tar.gz" -C "$PROJECT_INDENTIFIER/bin/Release/net7.0/publish" .
 echo "Копируем архив с приложением в плейбук..."
 cp "$CI_PROJECT_DIR/$PROJECT_NAME.tar.gz" $CI_PROJECT_DIR/deploy-testenv/roles/deploy/files/
 cd $CI_PROJECT_DIR/deploy-testenv
 envsubst < inventory.ini > inventory.ini.tmp && mv inventory.ini.tmp inventory.ini
 envsubst < roles/deploy/defaults/main.yaml > roles/deploy/defaults/main.yaml.tmp && mv roles/deploy/defaults/main.yaml.tmp roles/deploy/defaults/main.yaml
 echo "Записываем ключ..."
 echo "$SSH_PRIVATE_KEY" > ${PROJECT_NAME}_private_key
 chmod 777 ${PROJECT_NAME}_private_key 
 ansible-playbook -i inventory.ini deploy.yml
 ```
  
 Ждем завершения.