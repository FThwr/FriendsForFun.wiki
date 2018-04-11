<style type="text/css">
	table.tableizer-table {
		font-size: 12px;
		border: 1px solid #CCC; 
		font-family: Arial, Helvetica, sans-serif;
	} 
	.tableizer-table td {
		padding: 4px;
		margin: 3px;
		border: 1px solid #CCC;
	}
	.tableizer-table th {
		background-color: #104E8B; 
		color: #FFF;
		font-weight: bold;
	}
</style>
<table class="tableizer-table">
<thead><tr class="tableizer-firstrow"><th>Lfd. Nr.</th><th>Wer?</th><th>Was?</th><th>Warum?</th><th>Abgrenzungskriterien</th><th>&nbsp;</th></tr></thead><tbody>
 <tr><td>1</td><td>Nutzer</td><td>kann einen neuen Account anlegen</td><td>&nbsp;</td><td>Username, E-Mail-Adresse, Geburtsdatum, Geschlecht, (Aktiv)</td><td>&nbsp;</td></tr>
 <tr><td>2</td><td>Nutzer</td><td>kann Aktivität anlegen</td><td>&nbsp;</td><td>Kategorie, Aktivität, Min_Personenanzahl, Max_Personenanzahl, Beschreibung, Altersempfehlung, Aktiv</td><td>&nbsp;</td></tr>
 <tr><td>3</td><td>Nutzer</td><td>kann Ort anlegen</td><td>&nbsp;</td><td>Aktivität, Ort, PLZ, Straße, Beschreibung</td><td>Öffentliche Orte</td></tr>
 <tr><td>4</td><td>Nutzer</td><td>kann Event organisieren</td><td>&nbsp;</td><td>Aktivität, Ort, Uhrzeit, Datum, Beschreibung, Teilnehmer, Organisator, Aktiv</td><td>"Ort" kann NULL sein, dann aber in Beschreibung priv. Adresse bspw.</td></tr>
 <tr><td>5</td><td>Nutzer</td><td>kann andere Nutzer melden und kann dazu einen Kommentar abgeben</td><td>damit nicht grundlos Nutzer gemeldet werden</td><td>es wird darauf hingewiesen, unter welchen Bedingungen eine Meldung erfolgen sollte (z.B. Missbrauch, Beleidigungen)</td><td>&nbsp;</td></tr>
 <tr><td>6</td><td>Admin</td><td>kann Accounts sperren</td><td>&nbsp;</td><td>temporär und dauerhaft</td><td>&nbsp;</td></tr>
 <tr><td>7</td><td>Admin</td><td>kann Aktivitäten löschen</td><td>&nbsp;</td><td>und die dazugehörigen Events automatisch sperren </td><td>&nbsp;</td></tr>
 <tr><td>8</td><td>Admin</td><td>kann Events löschen</td><td>wenn diese berechtigt gemeldet werden </td><td>&nbsp;</td><td>&nbsp;</td></tr>
 <tr><td>21</td><td>Admin</td><td>kann Ort löschen</td><td>wegen Spam</td><td>&nbsp;</td><td>&nbsp;</td></tr>
 <tr><td>9</td><td>Nutzer</td><td>kann Aktivitäten melden und kann dazu einen Kommentar abgeben</td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td></tr>
 <tr><td>10</td><td>Nutzer</td><td>kann Events melden und kann dazu einen Kommentar abgeben</td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td></tr>
 <tr><td>11</td><td>Admin</td><td>bekommt eine Ansicht zu gemeldeten Datensätzen</td><td>&nbsp;</td><td>Petze, Kategorie (Aktivität, Event, Nutzer), Bezeichnung, Kommentar</td><td>&nbsp;</td></tr>
 <tr><td>12</td><td>Admin </td><td>entscheidet über gemeldete Datensätze</td><td>&nbsp;</td><td>löschen/sperren, aktivieren</td><td>&nbsp;</td></tr>
 <tr><td>13</td><td>Organisator (Nutzer)</td><td>darf selbst angelegte Events löschen</td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td></tr>
 <tr><td>14</td><td>Organisator (Nutzer)</td><td>darf selbst angelegte Events bearbeiten</td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td></tr>
 <tr><td>15</td><td>Nutzer</td><td>können sich zu Events anmelden</td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td></tr>
 <tr><td>16</td><td>Organisator (Nutzer)</td><td>entscheidet über angemeldete Teilnehmer</td><td>&nbsp;</td><td>Bestätigung/Ablehnung</td><td>&nbsp;</td></tr>
 <tr><td>17</td><td>Nutzer</td><td>kann seinen Account bearbeiten</td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td></tr>
 <tr><td>18</td><td>Nutzer</td><td>kann seinen Account löschen</td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td></tr>
 <tr><td>19</td><td>System</td><td>löscht Events einen Tag nachdem sie stattgefunden haben automatisch</td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td></tr>
 <tr><td>20</td><td>Nutzer</td><td>kann Aktivitäten bearbeiten</td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td></tr>
 <tr><td>22</td><td>Nutzer</td><td>bekommt Vorschläge für Events in seiner Nähe (dafür muss der Standort des Nutzer erfasst werden)</td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td></tr>
 <tr><td>23</td><td>Nutzer</td><td>kann Favoriten festlegen für Aktivitäten und Orte</td><td>&nbsp;</td><td>&nbsp;</td><td></td></tr>
</tbody></table>