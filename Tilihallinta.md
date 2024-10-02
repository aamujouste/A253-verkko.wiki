# AGLP-sääntö
Suuremmissa organisaatioissa on paljon käyttäjiä, jolloin kannattaa miettiä, miten on järkevää jakaa käyttöoikeuksia. Käyttäjätilejä (user account) voidaan luoda sekä konekohtaisesti (local account) että organisaatiotasolla käyttäen hyväksi hakemistopalvelimia (directory server). Windows-maailmassa hakemistopalvelimeina toimivat toimialueen hallintapalvelimet (Domain Controller), joissa on Active Directory-ohjelmisto (AD). **AGLP**-sääntö (Account to Global groups to Local groups then Permissions) on suositus siitä, miten käyttäjätunnukset ja ryhmät kannattaa luoda:

1. Luodaan käyttäjätunnus ja tehdään siihen liittyvät kirjautumisasetukset
2. Liitetään käyttäjätunnus 