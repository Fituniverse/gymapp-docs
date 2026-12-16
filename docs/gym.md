---
id: gym
title: Gestion de la salle
description: Gerez les informations de votre salle de sport
---

import NavPath from '@site/src/components/NavPath';

# Gestion de la salle

Gérez les informations de votre salle de sport depuis votre espace GYMAPP.

---

## Modifier les informations de la salle

Vous pouvez mettre à jour les informations de votre salle de sport à tout moment.

1. Accédez au formulaire de modification via le menu déroulant : <NavPath items={['GYM']} />

2. Modifiez les informations souhaitées

3. Définissez la position de votre salle sur la carte en recherchant une adresse ou en cliquant directement sur l'emplacement souhaité. Pensez à zoomer suffisamment sur la carte avant de cliquer pour obtenir une localisation précise

4. Définissez les jours et horaires d'ouverture/fermeture de votre salle

5. Enregistrez vos modifications :

   ![Gym edit form](/images/screenshots/gym/edit.png 'Gym edit form')

   :::info

   Ces informations seront visibles par les clients. La position définie sur la carte permet de localiser précisément votre salle et pourra être utilisée pour l'afficher à vos clients ou sur d'autres services de localisation. Si aucune position n'est définie, votre salle n'apparaîtra pas sur la carte.

   :::

---

## Uploader votre logo

Vous pouvez ajouter le logo de votre salle depuis le même formulaire. Il apparaîtra sur les documents généres par l'application.

      :::tip[Exigences]

      - Formats acceptés : PNG, JPG ou SVG
      - Taille 2 Mo maximum
      - Format: ratio carré (1:1) recommandé.

      :::

---

## Configurer les paramètres de la salle

Vous pouvez définir les paramètres globaux de votre salle de sport depuis l'interface de configuration.

1. Accédez aux paramètres : <NavPath items={['PARAMETRES']} />

2. Configurez les paramètres selon vos besoins et enregistrez :

   **Paramètres de notification**
   - _Autoriser l'envoi de reçus aux clients par Email_
   - _Autoriser l'envoi de rappels aux clients via Email_
   - _Autoriser l'envoi de rappels aux clients via Whatsapp_

   :::info

   La désactivation d'une notification est globale — elle s'applique à l'ensemble des clients de la salle.

   :::

   **Paramètres d'abonnement GYMAPP**


   - _Fixer la date de renouvellement_

   :::success[Remarque]
      **Option activée** : Le renouvellement conserve la date d'échéance initiale si celui-ci est effectué avant l'expiration de l'abonnement. En cas de renouvellement après expiration, la nouvelle échéance est calculée à partir de la date du renouvellement.

      **Option désactivée** : La date d'échéance est systématiquement décalée d'un jour supplémentaire à chaque renouvellement.
   :::


   **Paramètres régionaux**
   - _Pays_
   - _Fuseau horaire_
   - _Indicatif téléphonique_
   - _Devise_
   - _Plateforme de paiement_
   - _Devise de paiement (GYMAPP)_

   :::info

   Le fuseau horaire, l'indicatif et la devise sont automatiquement renseignés en fonction du pays sélectionné.

   :::


   ![Gym settings](/images/screenshots/gym/setting.png 'Gym settings')