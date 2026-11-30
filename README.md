# Étude et simulation des attaques KRACK contre WPA2

Projet du module **Sécurité des réseaux sans fil**.
Sujet : *Study and Simulation of Key Reinstallation Attacks against WPA2*.

- **Étudiants** : Mohamed Berguiga · Yahya Hattab · Mohamed Ali Jaziri
- **Encadrant** : Ahmed Ben Farah
- **Soutenance** : jeudi 3 décembre 2026

## Contenu du dépôt

| Fichier | Description |
|---|---|
| [`Rapport_KRACK_WPA2.pdf`](Rapport_KRACK_WPA2.pdf) | Rapport final (21 pages, 6 figures, 12 références) |
| [`Rapport_KRACK_WPA2.docx`](Rapport_KRACK_WPA2.docx) | Rapport au format Word (modifiable) |
| [`Presentation_KRACK_WPA2.pdf`](Presentation_KRACK_WPA2.pdf) | Diapositives de la soutenance (15 diapositives) |
| [`Guide_realisation_projet_KRACK.pdf`](Guide_realisation_projet_KRACK.pdf) | Étapes de réalisation, notions clés et préparation de la soutenance |
| [`wpa-Induction.pcap`](wpa-Induction.pcap) | Capture publique (wiki Wireshark) analysée dans la partie simulation |
| [`sources/`](sources) | Sources de la présentation (HTML/CSS), du guide et captures Wireshark |

## Résumé

KRACK (Vanhoef et Piessens, ACM CCS 2017) exploite la retransmission du message 3 du
4-way handshake WPA2 : le client réinstalle une clé déjà utilisée, ce qui remet à zéro le
numéro de paquet (nonce) de CCMP. Le même keystream est alors réutilisé
(`C1 ⊕ C2 = P1 ⊕ P2`), ce qui permet de déchiffrer ou de rejouer des trames sans connaître
le mot de passe.

## Simulation

1. **Analyse Wireshark** de la capture `wpa-Induction.pcap` (filtre `eapol`) : les quatre
   messages du handshake (trames 87, 89, 92, 94) et le bit *Install* du message 3.
2. **Modélisation** de trois scénarios (référence, client vulnérable, client corrigé) pour
   montrer la réutilisation du nonce et l'effet du correctif.

Aucune attaque n'a été menée sur un réseau réel : l'étude reste dans un cadre académique.

## Référence principale

M. Vanhoef, F. Piessens, « Key Reinstallation Attacks: Forcing Nonce Reuse in WPA2 »,
ACM CCS 2017 — [krackattacks.com](https://www.krackattacks.com)
