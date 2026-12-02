# Wdrożenie Windows Server 2022, Active Directory (AD DS) oraz podłączenie stacji klienckiej Windows 11

## 1. Cel projektu

Celem projektu było zaprojektowanie, wdrożenie oraz przetestowanie wyizolowanego środowiska laboratoryjnego opartego na usługach katalogowych **Active Directory Domain Services (AD DS)** w środowisku wirtualnym **Oracle VM VirtualBox**.

Zrealizowany zakres obejmuje:

* instalację i konfigurację początkową systemu **Windows Server 2022 Standard**,
* promocję serwera do roli kontrolera domeny (**Domain Controller**) oraz konfigurację zintegrowanej usługi **DNS**,
* konfigurację sieciową stacji roboczej **Windows 11**,
* diagnostykę i rozwiązanie problemów sieciowych, DNS oraz licencyjnych,
* pomyślne dołączenie stacji roboczej do domeny `krogas.local` i weryfikację logowania domenowego.

## 2. Architektura i topologia środowiska

```
+-------------------------------------------------------+
|       VirtualBox Internal Network: "intnet"           |
|              Podsieć: 192.168.10.0/24                 |
+---------------------------+---------------------------+
                            |
           +----------------+----------------+
           |                                 |
+----------+------------------+   +----------+------------------+
|        Server01 (DC)        |   |         DESKTOP-01          |
|  Windows Server 2022 Std    |   |      Windows 11 Pro         |
|  IP:  192.168.10.10/24      |   |  IP:  192.168.10.20/24      |
|  DNS: 127.0.0.1             |   |  DNS: 192.168.10.10         |
|  Role: AD DS, DNS, GC       |   |  Domena: krogas.local       |
+-----------------------------+   +-----------------------------+
```

### Specyfikacja maszyn wirtualnych

| Parametr | Kontroler Domeny (`Server01`) | Stacja robocza (`DESKTOP-01`) | 
| ----- | ----- | ----- | 
| **Hypervisor** | Oracle VM VirtualBox | Oracle VM VirtualBox | 
| **System operacyjny** | Windows Server 2022 Standard (Desktop Experience) | Windows 11 Pro *(po aktualizacji z Home)* | 
| **Nazwa hosta** | `Server01` | `DESKTOP-01` | 
| **Tryb sieci VirtualBox** | Internal Network (`intnet`) | Internal Network (`intnet`) | 
| **Adres IPv4** | `192.168.10.10` | `192.168.10.20` | 
| **Maska podsieci** | `255.255.255.0` | `255.255.255.0` | 
| **Serwer DNS** | `127.0.0.1` / `192.168.10.10` | `192.168.10.10` | 
| **Domena (FQDN / NetBIOS)** | `krogas.local` / `KROGAS` | `krogas.local` / `KROGAS` | 

## 3. Przebieg realizacji

### Etap 1: Instalacja i konfiguracja początkowa Windows Server 2022

1. Utworzono maszynę wirtualną w VirtualBox (min. 2 vCPU, 4 GB RAM, 50 GB dysku VDI).
2. Zainstalowano system **Windows Server 2022 Standard (Desktop Experience)** oraz ustawiono silne hasło dla konta `Administrator`.
3. Zmieniono domyślną nazwę hosta na **`Server01`**.
4. Przypisano statyczną adresację IPv4 (`192.168.10.10/24`) oraz ustawiono adres pętli zwrotnej (`127.0.0.1`) jako preferowany serwer DNS.

![Konfiguracja statycznego adresu IP i DNS na Server01](screenshots/UstawiamyStatyczneIP2.png)

### Etap 2: Instalacja roli AD DS i utworzenie domeny `krogas.local`

1. Z poziomu *Server Manager* (*Add Roles and Features*) zainstalowano rolę **Active Directory Domain Services** wraz z narzędziami administracyjnymi RSAT.
2. Przeprowadzono promocję serwera do kontrolera domeny (*Promote this server to a domain controller*).
3. Utworzono nowy las (*Add a new forest*) z domeną główną **`krogas.local`**, zdefiniowano hasło trybu awaryjnego **DSRM** i zaakceptowano domyślne ścieżki bazy `NTDS`, logów oraz `SYSVOL`.

![Promowanie serwera Server01 do roli kontrolera domeny krogas.local](screenshots/promowanie-serwera-do-kontrolera-domeny1.png)

4. Po automatycznym restarcie zweryfikowano poprawność logowania na konto domenowe `KROGAS\Administrator` oraz dostępność konsol *Active Directory Users and Computers*, *DNS Manager* i *Group Policy Management*.

### Etap 3: Konfiguracja i dołączenie stacji klienckiej Windows 11 (`DESKTOP-01`)

1. Umieszczono obie maszyny wirtualne we wspólnej sieci wewnętrznej VirtualBox (`intnet`).
2. Na stacji Windows 11 wskazano kontroler domeny (`192.168.10.10`) jako jedyny serwer DNS oraz skonfigurowano statyczny adres IP `192.168.10.20/24`.

![Konfiguracja serwera DNS na stacji Windows 11](screenshots/windows11-wskazanie-domeny2.png)

3. Zweryfikowano łączność sieciową i rozwiązywanie nazw (`ping krogas.local`, `Test-NetConnection` na port 53 oraz `nslookup krogas.local`).

![Pomyślny test rozwiązywania nazwy i łączności z domeną krogas.local](screenshots/windows11-wskazanie-domeny3test.png)

4. Dołączono stację `DESKTOP-01` do domeny `krogas.local` poprzez `sysdm.cpl`, wykonano restart i potwierdzono logowanie poświadczeniami domenowymi.

![Pomyślne dołączenie stacji DESKTOP-01 do domeny krogas.local](screenshots/windows11-zmiana-nazwy-komputera2.png)

5. Przywrócono aktywność **Zapory Windows Defender** na wszystkich profilach (`Domain`, `Private`, `Public`) i potwierdzono ciągłość działania usług.

### Etap 4: Struktura OU, zarządzanie kontami i polityka bezpieczeństwa (GPO)

1. **Jednostki organizacyjne (OU) i grupy zabezpieczeń:**
   * W konsoli *Active Directory Users and Computers* (`dsa.msc`) utworzono główną jednostkę organizacyjną **`Krogas`** z podziałem na działy i zasoby: `IT_departament`, `HR_departament`, `SALES_departament` oraz `workstations`.
   * Przeniesiono stację roboczą `DESKTOP-01` do dedykowanego OU `workstations` i przygotowano grupy zabezpieczeń (*Security Groups*).

   ![Struktura jednostek organizacyjnych OU w Active Directory](screenshots/OU_hierarchia.png)

2. **Zakładanie kont użytkowników i zarządzanie dostępem:**
   * Utworzono konta użytkowników domenowych w odpowiednich działach (m.in. `wojtek.dzialowy` w `HR_departament` oraz konto w `IT_departament` przypisane do `DESKTOP-01`) z wymuszeniem zmiany hasła przy pierwszym logowaniu (*User must change password at next logon*).
   * Przetestowano proces pierwszego logowania na stacji roboczej Windows 11, a także procedury resetowania haseł i odblokowywania kont.

   ![Wymuszenie zmiany hasła przy pierwszym logowaniu na stacji Windows 11](screenshots/OU_logowanie_do_stacji_roboczej.jpg)

3. **Polityka haseł i blokady kont (GPO — `Default Domain Policy`):**
   * W konsoli *Group Policy Management Editor* (`gpmc.msc`) skonfigurowano domenową politykę haseł (*Password Policy*): wymuszono minimalną długość hasła **`10` znaków** oraz wymagania złożoności (*Password must meet complexity requirements: Enabled*).

   ![Konfiguracja polityki haseł w Default Domain Policy](screenshots/Ustawianie_dlugosci_hasel_dla_wszystkich_uzytkownikow.png)

   * Skonfigurowano politykę blokady kont (*Account Lockout Policy*): blokada konta po **`3` nieudanych próbach logowania** na czas **`30` minut**, a następnie zweryfikowano jej działanie i procedurę odblokowywania konta.

   ![Konfiguracja blokady konta po 3 nieudanych próbach logowania](screenshots/blokowanie_uzytkownika_po_blednych3_logowaniach.png)
   
## 4. Troubleshooting — napotkane problemy i ich rozwiązania

Podczas wdrażania i łączenia stacji klienckiej z domeną wystąpiło kilka realnych problemów diagnostycznych, które zostały krok po kroku zidentyfikowane i usunięte:

### Problem 1: Zapytania DNS przechwytywane przez IPv6 dostawcy Internetu

* **Objaw:** Polecenie `ping 192.168.10.10` działało, jednak `ping krogas.local` kończył się niepowodzeniem. Polecenie `nslookup krogas.local` zwracało błąd `Non-existent domain`, kierując zapytania na serwer `2a02:a302:0:1::10`.
* **Przyczyna:** Windows 11 priorytetowo wykorzystywał protokół IPv6 i wysyłał zapytania DNS do zewnętrznego serwera DNS dostawcy Internetu, ignorując lokalny serwer `192.168.10.10`.
* **Rozwiązanie:** Wyłączono protokół **TCP/IPv6** we właściwościach karty sieciowej klienta (`ncpa.cpl`) oraz wyczyszczono pamięć podręczną DNS poleceniem `ipconfig /flushdns`.

### Problem 2: Brak odpowiedzi serwera DNS (`No response from server`) i błąd na porcie 53

* **Objaw:** Po wyłączeniu IPv6 klient kierował zapytania na `192.168.10.10`, ale zwracał `No response from server`, a `Test-NetConnection -ComputerName 192.168.10.10 -Port 53` kończył się wynikiem `TcpTestSucceeded : False` oraz `PingSucceeded : False`.
* **Przyczyna:** Analiza wyniku `Test-NetConnection` ujawniła niezgodność podsieci — stacja Windows 11 posiadała adres źródłowy `SourceAddress : 192.168.0.236` (sieć domowa/router), podczas gdy serwer działał w podsieci `192.168.10.0/24`. Ruch nie trafiał bezpośrednio do kontrolera domeny.
* **Rozwiązanie:**
  1. Zweryfikowano lokalne działanie usługi DNS i portu 53 bezpośrednio na `Server01` (`TcpTestSucceeded : True`).
  2. Przełączono karty sieciowe obu maszyn w VirtualBox na wspólną sieć **Internal Network (`intnet`)**.
  3. Ustawiono statyczny adres IP `192.168.10.20/24` na Windows 11 z DNS `192.168.10.10`.
  4. Po przywróceniu komunikacji ponownie włączono Zaporę Windows (`Set-NetFirewallProfile -Profile Domain,Public,Private -Enabled True`).

### Problem 3: Wyszarzona opcja „Domena” w zakładce Członkostwo (`sysdm.cpl`)

* **Objaw:** Mimo w pełni działającej sieci i DNS nie można było zaznaczyć opcji dołączenia do domeny w oknie właściwości systemu na Windows 11.
* **Przyczyna:** Weryfikacja poleceniem `winver` wykazała, że stacja robocza działała na edycji **Windows 11 Home**, która nie obsługuje dołączania do domeny Active Directory.
* **Rozwiązanie:** Przeprowadzono zmianę edycji systemu w środowisku testowym na **Windows 11 Pro** z wykorzystaniem generycznego klucza testowego Microsoft, co odblokowało funkcję dołączania do domeny i pozwoliło pomyślnie podpiąć komputer do `krogas.local`.

## 5. Plan dalszego rozwoju projektu (Roadmap)

* [x] Instalacja i konfiguracja początkowa Windows Server 2022 (`Server01`)
* [x] Wdrożenie Active Directory Domain Services (AD DS) i DNS (`krogas.local`)
* [x] Diagnostyka sieciowa i dołączenie stacji klienckiej Windows 11 Pro (`DESKTOP-01`) do domeny
* [ ] Zbudowanie struktury jednostek organizacyjnych (OU) oraz automatyzacja zakładania użytkowników i grup w **PowerShell** (import z CSV)
* [ ] Wdrożenie zasad grupy (**GPO**) — polityka haseł, ograniczenia dla użytkowników, standaryzacja środowiska
* [ ] Konfiguracja serwera plików, uprawnień NTFS/Share (z ABE) oraz automatycznego mapowania dysków sieciowych przez GPO
* [ ] Instalacja roli **DHCP** oraz konfiguracja strefy wyszukiwania wstecznego DNS (Reverse Lookup Zone)
