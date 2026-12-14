# Script de Sauvegarde MySQL

## Description
Ce script Bash automatisé effectue des sauvegardes complètes et incrémentales de toutes les bases de données MySQL. Il conserve les sauvegardes pendant un certain nombre de jours et purge automatiquement les sauvegardes expirées. Les sauvegardes peuvent être stockées localement et transférées vers un bucket S3 pour une conservation à long terme.

## Prérequis
- Serveur avec des privilèges root ou sudo
- MySQL installé et configuré
- AWS CLI configuré pour l'accès à S3

## Configuration
- **BACKUP_DIR** : Chemin de destination des fichiers de sauvegarde
- **BACKUP_HOST** : Nom d'hôte ou adresse IP du serveur de base de données
- **BACKUP_USER** : Nom d'utilisateur de la base de données
- **MYSQL_OPTS** : Options MySQL sécurisées
- **BACKUP_EXPIRATION_DAYS** : Délai de conservation des sauvegardes en jours
- **VERBOSE** : Mode verbose (Y/N)
- **GZIP_COMPRESSION** : Compression GZIP activée (Y/N)
- **ADD_DROP_DATABASE** : Ajout de l'option --add-drop-database (Y/N)
- **ADD_DROP_TABLE** : Ajout de l'option --add-drop-table (Y/N)
- **S3_BUCKET** : Nom du bucket S3
- **S3_FOLDER** : Dossier dans le bucket S3

## Création du fichier `.secret.cnf`
Les identifiants MySQL sont lus depuis un fichier `.secret.cnf` placé dans le répertoire d'exécution du script. Ce fichier est ignoré par Git (`.gitignore`) : il ne doit jamais être versionné.

```bash
cp .secret.cnf.example .secret.cnf
chmod 600 .secret.cnf    # lisible uniquement par son propriétaire
# puis renseignez user, password et host
```

Contenu attendu :

```ini
[client]
user=VOTRE_UTILISATEUR
password=VOTRE_MOT_DE_PASSE
host=VOTRE_HOTE
```

## Utilisation

```bash
sudo ./db-backup-s3.sh
```

Le script fait une sauvegarde **complète** ou **incrémentale** selon le jour de la semaine, envoie chaque fichier vers `S3_BUCKET/S3_FOLDER` avec `aws s3 cp`, puis supprime les sauvegardes locales plus anciennes que `BACKUP_EXPIRATION_DAYS`.

Exemple de planification quotidienne avec cron (2 h du matin) :

```cron
0 2 * * * cd /opt/db-backup-s3 && ./db-backup-s3.sh >> /var/log/db-backup-s3.log 2>&1
```
