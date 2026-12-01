# Kanye Countdown: pipeline CI/CD od commita do VM

Projekt pokazuje pełny pipeline DevOps: testy, build obrazu Docker, provisioning VM na Proxmoxie i automatyczny deploy za load balancerem. Aplikacja (licznik w Next.js) jest tylko prostym przykładem.

# Tech stack
- **Aplikacja:** Node.js 22, Next.js, pnpm, Jest
- **Konteneryzacja:** Docker, Docker Hub
- **CI/CD:** Jenkins
- **Infrastruktura:** Terraform, Proxmox
- **Konfiguracja i deploy:** Ansible
- **Serwer:** Nginx

# Flow

```mermaid
flowchart LR
    A[git push] --> C

    subgraph J[Jenkins]
        direction LR
        C[Test<br/>pnpm test] --> D[Build<br/>budowanie obrazu z Dockerfile]
        D --> E[Publish<br/>push do Docker Hub]
    end

    E --> F[Terraform<br/>VM na Proxmox]
    F --> G[Ansible<br/>konfiguracja i deploy]
```

1. **Clone**: Jenkins pobiera repo.
2. **Test**: buduje etap `builder` Dockerfile'a i odpala w nim `pnpm test`.
3. **Build**: buduje obraz produkcyjny z labelami OCI (commit, numer buildu, data) i taguje go `1.0.<BUILD_NUMBER>` oraz `latest`.
4. **Publish**: push `jpadlo/kanye-counter` do Docker Hub.
5. **Terraform**: tworzy VM i czeka maksymalnie 5 minut na jej IP, które zapisuje do `vm_ip.txt`.
6. **Deploy**: z IP generuje `inventory/hosts.ini` i uruchamia playbook Ansible.
7. **Post**: archiwizuje artefakty i usuwa lokalne obrazy.

# Dockerfile

Pakuje aplikację w gotowy obraz.

**Dobre praktyki:**
- **Multi-stage build** (`deps` → `builder` → `runner`). 
- **Lekki obraz bazowy** `node:22-alpine` i Next.js w trybie `standalone`.
- **Cache warstw**: najpierw kopiowane są `package.json` i `pnpm-lock.yaml`, a dopiero potem kod. Zmiana kodu nie wymusza ponownej instalacji zależności.
- **Powtarzalne buildy**: `pnpm install --frozen-lockfile` i wersja pnpm przypięta przez corepack.
- **Użytkownik bez roota** (`nextjs`, UID 1001) i pliki z `--chown`.
- **Metadane OCI** (`revision`, `created`, numer buildu) przekazywane przez `ARG`, co pozwala namierzyć, z którego commita pochodzi obraz.

# Jenkins

Orkiestruje cały proces od commita do działającej strony. Testuje, buduje i publikuje obraz, a potem wywołuje Terraform i Ansible.

**Dobre praktyki:**
- **Pipeline jako kod**
- **Fail fast**: testy przed buildem
- **Sekrety tylko w Jenkins Credentials**. Do Docker Hub logowanie idzie przez `--password-stdin`, więc hasło nie pojawia się w logach.
- **Wersjonowanie obrazów**: niezmienny tag `1.0.<BUILD_NUMBER>` obok `latest`.
- **Sprzątanie** w `post { always }`: `docker rmi`, `docker logout` i archiwizacja artefaktów niezależnie od wyniku.

# Ansible

**Za co odpowiada:** konfiguruje świeżą VM i wdraża na nią aplikację. Instaluje Docker i Nginx, generuje certyfikat SSL, uruchamia kontenery i ustawia load balancer.

**Dobre praktyki:**
- **Idempotentność**
- **Dynamiczne inventory**: `hosts.ini` generuje Jenkins na podstawie outputu Terraforma, bez zahardkodowanych IP.
- **Redundancja instancji**: 2 instancje aplikacji za Nginx.
- **Bezpieczeństwo ruchu**: HTTPS i przekierowanie 80 → 443, nagłówki `X-Forwarded-*`.
- **Weryfikacja deployu**: Smoke test

# Terraform

Tworzy infrastrukturę, czyli VM na Proxmoxie sklonowaną z szablonu Ubuntu, i zwraca jej IP dla kolejnych kroków.

**Dobre praktyki:**
- **State poza workspace'em**: backend `local` w `/var/jenkins_home/terraform-state/` przeżywa czyszczenie workspace'u, więc kolejne buildy nie tworzą duplikatów VM.
- **Cloud-init**: użytkownik i klucz SSH są wstrzykiwane przy tworzeniu VM, bez haseł. IP z DHCP.
