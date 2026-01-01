# 📚 Cours ABAP : Function Modules & BAPI

## 🎯 Objectifs du cours
- Comprendre les Function Modules (FM) et leur utilité
- Maîtriser les BAPI et leurs spécificités
- Savoir créer, utiliser et appeler des FM/BAPI
- Appliquer les bonnes pratiques modernes ABAP

---

## 1️⃣ LES FUNCTION MODULES (FM)

### 📖 Définition
Un **Function Module** est un bloc de code réutilisable stocké dans une **Function Group** (SE37). Il peut être appelé depuis n'importe quel programme ABAP et permet d'encapsuler une logique métier.

### 🔑 Caractéristiques principales
- **Réutilisabilité** : Code partageable entre plusieurs programmes
- **Modularité** : Séparation des responsabilités
- **Paramètres** : Import, Export, Changing, Tables
- **Exceptions** : Gestion centralisée des erreurs
- **Remote-Enabled** : Peut être appelé via RFC

---

### 📝 Structure d'un Function Module

#### Transaction de création : **SE37**

```abap
FUNCTION z_calculer_tva.
*"----------------------------------------------------------------------
*"*"Interface locale :
*"  IMPORTING
*"     VALUE(iv_montant_ht) TYPE p DECIMALS 2
*"     VALUE(iv_taux_tva) TYPE p DECIMALS 2 DEFAULT '20.00'
*"  EXPORTING
*"     VALUE(ev_montant_ttc) TYPE p DECIMALS 2
*"     VALUE(ev_montant_tva) TYPE p DECIMALS 2
*"  EXCEPTIONS
*"      montant_negatif
*"      taux_invalide
*"----------------------------------------------------------------------

  " 📌 Variables locales
  DATA: lv_tva TYPE p DECIMALS 2.

  " ✅ Validation des entrées
  IF iv_montant_ht < 0.
    MESSAGE e001(z_messages) WITH 'Montant HT négatif' RAISING montant_negatif.
  ENDIF.

  IF iv_taux_tva <= 0 OR iv_taux_tva > 100.
    MESSAGE e002(z_messages) WITH 'Taux TVA invalide' RAISING taux_invalide.
  ENDIF.

  " 🧮 Calcul de la TVA
  lv_tva = iv_montant_ht * ( iv_taux_tva / 100 ).
  ev_montant_tva = lv_tva.
  ev_montant_ttc = iv_montant_ht + lv_tva.

ENDFUNCTION.
```

---

### 🚀 Appel d'un Function Module

#### ✅ Exemple 1 : Appel basique

```abap
REPORT z_test_fm_tva.

DATA: lv_ht  TYPE p DECIMALS 2 VALUE '100.00',
      lv_ttc TYPE p DECIMALS 2,
      lv_tva TYPE p DECIMALS 2.

" 📞 Appel du FM
CALL FUNCTION 'Z_CALCULER_TVA'
  EXPORTING
    iv_montant_ht  = lv_ht
    iv_taux_tva    = '20.00'
  IMPORTING
    ev_montant_ttc = lv_ttc
    ev_montant_tva = lv_tva
  EXCEPTIONS
    montant_negatif = 1
    taux_invalide   = 2
    OTHERS          = 3.

" 🔍 Vérification du retour
IF sy-subrc = 0.
  WRITE: / 'Montant HT :', lv_ht,
         / 'TVA       :', lv_tva,
         / 'Montant TTC:', lv_ttc.
ELSE.
  " ⚠️ Gestion des erreurs avec message SE91
  MESSAGE ID sy-msgid TYPE 'E' NUMBER sy-msgno
          WITH sy-msgv1 sy-msgv2 sy-msgv3 sy-msgv4.
ENDIF.
```

#### ✅ Exemple 2 : Appel avec TRY-CATCH (Modern ABAP)

```abap
DATA: lv_ht  TYPE p DECIMALS 2 VALUE '100.00',
      lv_ttc TYPE p DECIMALS 2,
      lv_tva TYPE p DECIMALS 2.

TRY.
    CALL FUNCTION 'Z_CALCULER_TVA'
      EXPORTING
        iv_montant_ht  = lv_ht
        iv_taux_tva    = '20.00'
      IMPORTING
        ev_montant_ttc = lv_ttc
        ev_montant_tva = lv_tva
      EXCEPTIONS
        montant_negatif = 1
        taux_invalide   = 2
        OTHERS          = 3.

    IF sy-subrc <> 0.
      " 🔥 Lever une exception si erreur
      RAISE EXCEPTION TYPE cx_sy_dyn_call_error.
    ENDIF.

    " ✅ Traitement si succès
    WRITE: / 'Calcul réussi - TTC:', lv_ttc.

  CATCH cx_sy_dyn_call_error INTO DATA(lx_error).
    " ⚠️ Gestion centralisée des erreurs
    WRITE: / 'Erreur lors du calcul:', lx_error->get_text( ).
ENDTRY.
```

---

### 🏗️ Types de paramètres

| Type | Description | Passage | Usage |
|------|-------------|---------|-------|
| **IMPORTING** | Entrées de la fonction | Par valeur ou référence | Données fournies par l'appelant |
| **EXPORTING** | Sorties de la fonction | Par valeur ou référence | Résultats retournés |
| **CHANGING** | Entrée/Sortie | Par référence | Modifie la valeur d'origine |
| **TABLES** | Tables internes | Par référence | ⚠️ Obsolète, utiliser CHANGING |

#### 💡 Exemple avec CHANGING

```abap
FUNCTION z_maj_client.
*"----------------------------------------------------------------------
*"  CHANGING
*"     VALUE(cs_client) TYPE zkna1
*"  EXCEPTIONS
*"      client_non_trouve
*"----------------------------------------------------------------------

  DATA: lv_kunnr TYPE kunnr.

  lv_kunnr = cs_client-kunnr.

  " 🔍 Vérifier si le client existe
  SELECT SINGLE * FROM kna1
    INTO @DATA(ls_kna1)
    WHERE kunnr = @lv_kunnr.

  IF sy-subrc <> 0.
    MESSAGE e003(z_messages) WITH 'Client non trouvé' RAISING client_non_trouve.
  ENDIF.

  " ✏️ Mise à jour des données
  cs_client-name1 = ls_kna1-name1.
  cs_client-ort01 = ls_kna1-ort01.

ENDFUNCTION.
```

**Appel :**

```abap
DATA: ls_client TYPE zkna1.

ls_client-kunnr = '0000100000'.

CALL FUNCTION 'Z_MAJ_CLIENT'
  CHANGING
    cs_client = ls_client
  EXCEPTIONS
    client_non_trouve = 1
    OTHERS            = 2.

IF sy-subrc = 0.
  WRITE: / 'Client mis à jour:', ls_client-name1.
ENDIF.
```

---

## 2️⃣ LES BAPI (Business Application Programming Interface)

### 📖 Définition
Les **BAPI** sont des Function Modules **standardisés SAP** qui permettent d'accéder aux données et processus métier de manière **sécurisée et cohérente**. Ils respectent des **règles strictes** définies par SAP.

### 🔑 Différences FM classique vs BAPI

| Critère | Function Module | BAPI |
|---------|----------------|------|
| **Création** | Développeur (SE37) | SAP Standard |
| **Nomenclature** | Z*, Y* | BAPI_* |
| **Commit** | Possible | ❌ JAMAIS dans la BAPI |
| **Transactionnel** | Variable | Toujours |
| **Documentation** | Optionnelle | Obligatoire |
| **Stabilité** | Dépend du dev | Garantie SAP |

### ⚠️ Règles d'or des BAPI

1. **JAMAIS de COMMIT WORK dans une BAPI**
   - Les BAPI ne gèrent pas la fin de transaction
   - Toujours appeler `BAPI_TRANSACTION_COMMIT` après

2. **Structure RETURN standardisée**
   - Table `BAPIRET2` pour les messages
   - Type de message : S (Success), E (Error), W (Warning), I (Info)

3. **Gestion des erreurs cohérente**
   - Toujours vérifier la table RETURN
   - Ne pas se fier uniquement à sy-subrc

---

### 🚀 Exemples de BAPI courantes

#### ✅ Exemple 1 : Création d'un client (BAPI_CUSTOMER_CREATEFROMDATA1)

```abap
REPORT z_create_customer.

DATA: ls_customer_data TYPE bapidefaults,
      ls_address       TYPE bapiaddr3,
      lt_return        TYPE TABLE OF bapiret2,
      lv_customer      TYPE kunnr.

" 📝 Remplissage des données du client
ls_address-name          = 'ENTREPRISE DEMO'.
ls_address-city          = 'PARIS'.
ls_address-postl_cod1    = '75001'.
ls_address-country       = 'FR'.
ls_address-langu         = 'F'.

ls_customer_data-cust_type = 'B'.  " Type de client (B = Business)

" 📞 Appel de la BAPI
CALL FUNCTION 'BAPI_CUSTOMER_CREATEFROMDATA1'
  EXPORTING
    pi_personaldata       = ls_address
    pi_copyreference      = space
  IMPORTING
    customerno            = lv_customer
  TABLES
    return                = lt_return.

" 🔍 Vérification des erreurs
READ TABLE lt_return WITH KEY type = 'E' TRANSPORTING NO FIELDS.

IF sy-subrc = 0.
  " ⚠️ Erreur détectée
  WRITE: / '❌ Erreur lors de la création du client:'.
  LOOP AT lt_return INTO DATA(ls_message) WHERE type = 'E'.
    WRITE: / ls_message-message.
  ENDLOOP.

  " 🔄 Annulation
  CALL FUNCTION 'BAPI_TRANSACTION_ROLLBACK'.

ELSE.
  " ✅ Succès - Commit de la transaction
  CALL FUNCTION 'BAPI_TRANSACTION_COMMIT'
    EXPORTING
      wait = 'X'.  " Attendre la fin du commit

  WRITE: / '✅ Client créé avec succès:', lv_customer.
ENDIF.
```

---

#### ✅ Exemple 2 : Lecture d'un article (BAPI_MATERIAL_GET_DETAIL)

```abap
REPORT z_read_material.

DATA: lv_matnr        TYPE matnr VALUE '000000000000100000',
      ls_material     TYPE bapi_mara,
      ls_description  TYPE bapi_makt,
      lt_return       TYPE TABLE OF bapiret2.

" 📞 Appel de la BAPI
CALL FUNCTION 'BAPI_MATERIAL_GET_DETAIL'
  EXPORTING
    material              = lv_matnr
  IMPORTING
    material_general_data = ls_material
    materialdescription   = ls_description
  TABLES
    return                = lt_return.

" 🔍 Vérification des erreurs
READ TABLE lt_return WITH KEY type = 'E' TRANSPORTING NO FIELDS.

IF sy-subrc = 0.
  " ⚠️ Erreur
  LOOP AT lt_return INTO DATA(ls_msg) WHERE type = 'E'.
    WRITE: / '❌', ls_msg-message.
  ENDLOOP.
ELSE.
  " ✅ Affichage des données
  WRITE: / 'Article        :', ls_material-material,
         / 'Description    :', ls_description-matl_desc,
         / 'Type article   :', ls_material-matl_type,
         / 'Unité de base  :', ls_material-base_uom.
ENDIF.
```

---

#### ✅ Exemple 3 : Modification d'un article (BAPI_MATERIAL_SAVEDATA)

```abap
REPORT z_update_material.

DATA: lv_matnr            TYPE matnr VALUE '000000000000100000',
      ls_headdata         TYPE bapimathead,
      ls_clientdata       TYPE bapi_mara,
      ls_clientdatax      TYPE bapi_marax,  " X = champs à modifier
      ls_materialdesc     TYPE bapi_makt,
      lt_return           TYPE TABLE OF bapiret2.

" 📝 Définition de l'article à modifier
ls_headdata-material = lv_matnr.

" 📝 Nouvelles données
ls_clientdata-base_uom = 'KG'.
ls_clientdatax-base_uom = 'X'.  " ✅ Indique que ce champ doit être mis à jour

ls_materialdesc-matl_desc = 'NOUVELLE DESCRIPTION'.
ls_materialdesc-langu = 'FR'.

" 📞 Appel de la BAPI
CALL FUNCTION 'BAPI_MATERIAL_SAVEDATA'
  EXPORTING
    headdata            = ls_headdata
    clientdata          = ls_clientdata
    clientdatax         = ls_clientdatax
    materialdescription = ls_materialdesc
  TABLES
    returnmessages      = lt_return.

" 🔍 Vérification des erreurs
READ TABLE lt_return WITH KEY type = 'E' TRANSPORTING NO FIELDS.

IF sy-subrc = 0.
  " ⚠️ Erreur
  LOOP AT lt_return INTO DATA(ls_msg) WHERE type = 'E'.
    WRITE: / '❌', ls_msg-message.
  ENDLOOP.

  CALL FUNCTION 'BAPI_TRANSACTION_ROLLBACK'.

ELSE.
  " ✅ Commit
  CALL FUNCTION 'BAPI_TRANSACTION_COMMIT'
    EXPORTING
      wait = 'X'.

  WRITE: / '✅ Article modifié avec succès'.
ENDIF.
```

---

### 📋 BAPI les plus utilisées

#### 🧑‍💼 Gestion des clients (KNA1)
```abap
BAPI_CUSTOMER_CREATEFROMDATA1  " Créer un client
BAPI_CUSTOMER_GETDETAIL2       " Lire les données client
BAPI_CUSTOMER_CHANGEFROMDATA1  " Modifier un client
```

#### 📦 Gestion des articles (MARA)
```abap
BAPI_MATERIAL_GET_DETAIL       " Lire un article
BAPI_MATERIAL_SAVEDATA         " Créer/Modifier un article
```

#### 🏭 Gestion des commandes (VBAK/VBAP)
```abap
BAPI_SALESORDER_CREATEFROMDAT2 " Créer une commande
BAPI_SALESORDER_GETLIST        " Liste des commandes
BAPI_SALESORDER_CHANGE         " Modifier une commande
```

#### 💼 Gestion des achats (EKKO/EKPO)
```abap
BAPI_PO_CREATE1                " Créer une commande d'achat
BAPI_PO_CHANGE                 " Modifier une commande d'achat
BAPI_PO_GETDETAIL              " Détail d'une commande
```

---

## 3️⃣ BONNES PRATIQUES

### ✅ DO's (À FAIRE)

1. **Toujours utiliser des variables locales**
   ```abap
   DATA: lv_result TYPE i.  " ✅ Variable locale
   ```

2. **Gérer les exceptions explicitement**
   ```abap
   CALL FUNCTION 'Z_MY_FM'
     EXCEPTIONS
       error_1 = 1
       error_2 = 2
       OTHERS  = 3.
   
   CASE sy-subrc.
     WHEN 1.
       " Traiter error_1
     WHEN 2.
       " Traiter error_2
     WHEN OTHERS.
       " Traiter autres erreurs
   ENDCASE.
   ```

3. **Utiliser SE91 pour les messages**
   ```abap
   MESSAGE e001(z_messages) WITH lv_var RAISING exception_name.
   ```

4. **Toujours faire COMMIT après une BAPI de modification**
   ```abap
   CALL FUNCTION 'BAPI_TRANSACTION_COMMIT'
     EXPORTING
       wait = 'X'.
   ```

5. **Vérifier la table RETURN des BAPI**
   ```abap
   READ TABLE lt_return WITH KEY type = 'E' TRANSPORTING NO FIELDS.
   IF sy-subrc = 0.
     " Erreur détectée
   ENDIF.
   ```

---

### ❌ DON'Ts (À ÉVITER)

1. **❌ JAMAIS de WRITE ou BREAK-POINT dans un FM de production**

2. **❌ JAMAIS de COMMIT dans une BAPI**
   ```abap
   " ❌ INTERDIT
   FUNCTION bapi_my_custom.
     " ...
     COMMIT WORK.  " ❌ NE JAMAIS FAIRE ÇA
   ENDFUNCTION.
   ```

3. **❌ Éviter les TABLES parameters (obsolète)**
   ```abap
   " ❌ Obsolète
   TABLES: it_data TYPE standard table of t_data.
   
   " ✅ Utiliser CHANGING à la place
   CHANGING: ct_data TYPE standard table of t_data.
   ```

4. **❌ Ne pas se fier uniquement à sy-subrc pour les BAPI**
   ```abap
   " ❌ Incomplet
   CALL FUNCTION 'BAPI_XXX'.
   IF sy-subrc = 0.  " ❌ Pas suffisant !
   
   " ✅ Toujours vérifier la table RETURN
   READ TABLE lt_return WITH KEY type = 'E' TRANSPORTING NO FIELDS.
   ```

5. **❌ Éviter plus de 2 niveaux de boucles imbriquées**

---

## 4️⃣ CHECKLIST DE DÉVELOPPEMENT

### 📋 Avant de créer un FM/BAPI

- [ ] Le FM est-il vraiment nécessaire ou le code peut-il rester local ?
- [ ] Un FM SAP standard fait-il déjà ce travail ?
- [ ] La fonction a-t-elle une responsabilité unique et claire ?
- [ ] Les paramètres sont-ils bien typés ?

### 📋 Pendant le développement

- [ ] Variables locales uniquement (DATA: lv_xxx)
- [ ] Messages SE91 utilisés
- [ ] Exceptions définies et gérées
- [ ] Commentaires clairs et pertinents
- [ ] Maximum 2 niveaux de boucles
- [ ] TRY-CATCH placés stratégiquement

### 📋 Après développement

- [ ] Tests unitaires effectués
- [ ] Documentation FM complétée
- [ ] Code Review effectué
- [ ] Vérification ATC (Code Inspector)
- [ ] Pas de WRITE/BREAK-POINT

---

## 5️⃣ EXEMPLE COMPLET : GESTION DE STOCK

### 🎯 Cas pratique : FM custom + BAPI SAP

```abap
*&---------------------------------------------------------------------*
*& Report  Z_GESTION_STOCK
*&---------------------------------------------------------------------*
*& Description : Exemple complet de gestion de stock
*&              - Vérification du stock via FM custom
*&              - Création de mouvement via BAPI SAP
*&---------------------------------------------------------------------*
REPORT z_gestion_stock.

" 📊 Déclarations
DATA: lv_matnr       TYPE matnr VALUE '000000000000100000',
      lv_werks       TYPE werks_d VALUE '1000',
      lv_lgort       TYPE lgort_d VALUE '0001',
      lv_qte_dispo   TYPE labst,
      lv_qte_demande TYPE menge_d VALUE '10',
      lt_return      TYPE TABLE OF bapiret2.

" ═══════════════════════════════════════════════════════════════════
" ÉTAPE 1 : Vérifier le stock disponible (FM Custom)
" ═══════════════════════════════════════════════════════════════════
CALL FUNCTION 'Z_GET_STOCK_DISPONIBLE'
  EXPORTING
    iv_matnr     = lv_matnr
    iv_werks     = lv_werks
    iv_lgort     = lv_lgort
  IMPORTING
    ev_qte_dispo = lv_qte_dispo
  EXCEPTIONS
    no_stock     = 1
    OTHERS       = 2.

IF sy-subrc <> 0.
  WRITE: / '❌ Erreur lors de la vérification du stock'.
  EXIT.
ENDIF.

WRITE: / 'Stock disponible:', lv_qte_dispo.

" ═══════════════════════════════════════════════════════════════════
" ÉTAPE 2 : Vérifier si stock suffisant
" ═══════════════════════════════════════════════════════════════════
IF lv_qte_dispo < lv_qte_demande.
  WRITE: / '⚠️ Stock insuffisant !',
         / '   Demandé :', lv_qte_demande,
         / '   Disponible:', lv_qte_dispo.
  EXIT.
ENDIF.

" ═══════════════════════════════════════════════════════════════════
" ÉTAPE 3 : Créer un mouvement de stock (BAPI SAP)
" ═══════════════════════════════════════════════════════════════════
DATA: ls_goodsmvt_header TYPE bapi2017_gm_head_01,
      ls_goodsmvt_code   TYPE bapi2017_gm_code,
      lt_goodsmvt_item   TYPE TABLE OF bapi2017_gm_item_create,
      ls_goodsmvt_item   TYPE bapi2017_gm_item_create,
      lv_materialdoc     TYPE bapi2017_gm_head_ret-mat_doc.

" 📝 Entête du mouvement
ls_goodsmvt_header-pstng_date = sy-datum.
ls_goodsmvt_header-doc_date   = sy-datum.

" 📝 Code mouvement (261 = Sortie pour ordre de fabrication)
ls_goodsmvt_code-gm_code = '03'.  " MB01

" 📝 Ligne du mouvement
ls_goodsmvt_item-material    = lv_matnr.
ls_goodsmvt_item-plant       = lv_werks.
ls_goodsmvt_item-stge_loc    = lv_lgort.
ls_goodsmvt_item-move_type   = '261'.
ls_goodsmvt_item-entry_qnt   = lv_qte_demande.
ls_goodsmvt_item-move_reas   = '0000'.
APPEND ls_goodsmvt_item TO lt_goodsmvt_item.

" 📞 Appel BAPI de création de mouvement
CALL FUNCTION 'BAPI_GOODSMVT_CREATE'
  EXPORTING
    goodsmvt_header  = ls_goodsmvt_header
    goodsmvt_code    = ls_goodsmvt_code
  IMPORTING
    materialdocument = lv_materialdoc
  TABLES
    goodsmvt_item    = lt_goodsmvt_item
    return           = lt_return.

" 🔍 Vérification des erreurs
READ TABLE lt_return WITH KEY type = 'E' TRANSPORTING NO FIELDS.

IF sy-subrc = 0.
  " ⚠️ Erreur
  WRITE: / '❌ Erreur lors de la création du mouvement:'.
  LOOP AT lt_return INTO DATA(ls_msg) WHERE type = 'E'.
    WRITE: / '  -', ls_msg-message.
  ENDLOOP.

  " 🔄 Rollback
  CALL FUNCTION 'BAPI_TRANSACTION_ROLLBACK'.

ELSE.
  " ✅ Succès - Commit
  CALL FUNCTION 'BAPI_TRANSACTION_COMMIT'
    EXPORTING
      wait = 'X'.

  WRITE: / '✅ Mouvement de stock créé avec succès',
         / '   Document matière:', lv_materialdoc,
         / '   Quantité sortie :', lv_qte_demande.
ENDIF.
```

---

### 📝 FM Custom associé : Z_GET_STOCK_DISPONIBLE

```abap
FUNCTION z_get_stock_disponible.
*"----------------------------------------------------------------------
*"*"Interface locale :
*"  IMPORTING
*"     VALUE(iv_matnr) TYPE  matnr
*"     VALUE(iv_werks) TYPE  werks_d
*"     VALUE(iv_lgort) TYPE  lgort_d
*"  EXPORTING
*"     VALUE(ev_qte_dispo) TYPE  labst
*"  EXCEPTIONS
*"      no_stock
*"----------------------------------------------------------------------

  " 📌 Variable locale
  DATA: lv_labst TYPE labst.

  " 🔍 Lecture du stock
  SELECT SINGLE labst
    FROM mard
    INTO @lv_labst
    WHERE matnr = @iv_matnr
      AND werks = @iv_werks
      AND lgort = @iv_lgort.

  IF sy-subrc <> 0 OR lv_labst IS INITIAL.
    " ⚠️ Pas de stock
    MESSAGE e004(z_messages) WITH 'Aucun stock trouvé' RAISING no_stock.
  ENDIF.

  " ✅ Retour de la quantité
  ev_qte_dispo = lv_labst.

ENDFUNCTION.
```

---

## 🎓 RÉSUMÉ

### Function Modules
- ✅ Créés via SE37
- ✅ Réutilisables et modulaires
- ✅ Gestion des exceptions
- ✅ Paramètres typés (IMPORTING, EXPORTING, CHANGING)

### BAPI
- ✅ FM standardisés SAP
- ✅ **JAMAIS de COMMIT dans la BAPI**
- ✅ Toujours appeler `BAPI_TRANSACTION_COMMIT` après modification
- ✅ Vérifier la table RETURN (pas seulement sy-subrc)
- ✅ Structure BAPIRET2 pour les messages

### Bonnes pratiques
- ✅ Variables locales uniquement
- ✅ Messages SE91
- ✅ TRY-CATCH stratégiques
- ✅ Maximum 2 niveaux de boucles
- ✅ Pas de WRITE/BREAK-POINT en production

---

## 📚 RESSOURCES

- **Transactions importantes**
  - SE37 : Function Builder
  - SE80 : Object Navigator (Function Groups)
  - SE91 : Message Maintenance

- **Tables utiles**
  - TFDIR : Répertoire des Function Modules
  - ENLFDIR : Répertoire additionnel

- **Documentation SAP**
  - BAPI Explorer (Transaction BAPI)
  - SAP Help Portal

---

**📅 Dernière mise à jour :** Décembre 2024  
**👨‍💻 Auteur :** Michel - Hanalytics Project  
**📄 Licence :** MIT - AiKanSya
