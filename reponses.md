QB:
la balise header sert à spécifier un entete de la page
la balise main contient le contenu de la page
la balise section permet de diviser le contenu en plusieurs parties selon les sujets
la balise footer sert a afficher le partie inférieure de la page 
QC:
la balise meta viewport sert a adapter l'affichage d'une page web a la taille de l'ecran de l'appareil
QD:
m- pour les classes qui définissentmargin
p- pour les classes qui définissentpadding
t- pour les classes qui définissent margin-topoupadding-top
b- pour les classes qui définissent margin-bottomoupadding-bottom
s- (début) pour les classes qui définissent margin-leftou padding-leften LTR, margin-rightou padding-righten RTL
e- (fin) pour les classes qui définissent margin-rightou padding-righten LTR, margin-leftou padding-leften RTL
x- pour les classes qui définissent à la fois *-leftet*-right
y- pour les classes qui définissent à la fois *-topet*-bottom
QE:
la valeur de data-bs-target doit correspondre a l'identifiant id de la liste
la classe show apparait quand la liste est ouverte
Le design reste fonctionnel grâce au CSS Bootstrap.
La croix ne fonctionne plus./Le bouton ne peut plus afficher ou cacher la liste.Conclusion : JavaScript Bootstrap est nécessaire pour l'interactivité.
aria-label : donne un nom compréhensible aux lecteurs d'écran./aria-expanded : indique si la liste est ouverte (true) ou fermée (false).
QF
<table border="1">
    <tr>
      <th>Critère</th>
      <th>CDN</th>
      <th>Local</th>
    </tr>
    <tr>
      <td><strong>Fonctionne sans Internet</strong></td>
      <td><strong>Non</strong> avec internet</td>
      <td><strong>Oui</strong> sans internet</td>
    </tr>
    <tr>
      <td><strong>Taille du projet</strong></td>
      <td><strong>Très légère</strong> (aucun fichier externe n'est ajouté au dossier du projet, seulement deux liens dans le HTML).</td>
      <td><strong>Plus lourde</strong> (augmente la taille du projet de quelques centaines de Ko à cause des fichiers CSS et JS ajoutés).</td>
    </tr>
    <tr>
      <td><strong>Mise à jour de Bootstrap</strong></td>
      <td><strong>Très simple et rapide</strong> (il suffit de changer le numéro de version dans les URL du fichier HTML).</td>
      <td><strong>Manuelle</strong> (il faut télécharger les nouveaux fichiers et remplacer manuellement les anciens dans les dossiers <code>css/</code> et <code>js/</code>).</td>
    </tr>
    <tr>
      <td><strong>Cas où je le choisirais</strong></td>
      <td>
        <ul>
          <li>Pour un <strong>site public en ligne</strong> (chargement rapide grâce aux serveurs mondiaux et au cache partagé des visiteurs).</li>
          <li>Pour un <strong>prototypage rapide</strong> ou des tests sans vouloir gérer de fichiers.</li>
        </ul>
      </td>
      <td>
        <ul>
          <li>Pour une application <strong>intranet / hors ligne</strong> (sans accès Internet).</li>
          <li>Pour garder un <strong>contrôle total</strong> sur la version utilisée et ne pas dépendre d'un serveur externe.</li>
        </ul>
      </td>
    </tr>
</table>
QG:
<table>
<tr>
<th>Bootstrap 4</th>	<th>Bootstrap 5</th>
</tr>
<tr>
<td>data-toggle="collapse"</td>	<td>à compléter</td>
</tr>
<tr>
<td>w-100</td>	<td>à compléter</td>
</tr>
<tr>
<td>mr-2	<td>à compléter</td>
</tr>
<tr>
<td>text-left	<td>à compléter</td>
</tr>
<tr>
<td>custom-control custom-checkbox</td>	<td>à compléter</td>
</tr>
<tr>
<td>badge-success</td>	<td> compléter</td>
</tr>
<tr>
<td>close	<td>à compléter</td>
</tr>
</table>

