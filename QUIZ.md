# Mini-quiz de validation

1. Quelle est la différence entre CMD et ENTRYPOINT ?

- CMD est la commande par défaut
- ENTRYPOINT est la commande principale
  CMD peut-être overried tandis que ENTRYPOINT ne peut pas

2. Comment inspecter les variables d'enrivonnement d'un conteneur en cours d'exécution

```bash
$ docker exec -it mon_conteneur bash
$ env
```

3. Comment diagnostiquer un build qui échoue derrière une proxy d'entreprise ?
   ...

4. Quelle commande permet de voir l'espace disque occupé par Docker ?

```bash
$ docker info
```

5. pourquoi `--rm` est utile en développement
   Car dans la commande pour run un conteneur si on ajoute `--rm` ca permet au stop de supp le conteneur
