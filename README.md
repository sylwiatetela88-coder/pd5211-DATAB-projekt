# Projekt: System zarządzania danymi bioinformatycznymi
**Numer słuchacza:** pd5211

## Opis Projektu
Celem projektu było zaprojektowanie i implementacja relacyjnej bazy danych do zarządzania danymi bioinformatycznymi (pacjenci, próbki, badania genetyczne).

## Struktura Bazy Danych
Zaimplementowano następujące tabele i relacje:
- **patients**: Dane pacjentów.
- **samples**: Próbki biologiczne (relacja 1:N z pacjentami).
- **tests**: Słownik badań (np. WGS, SNP Array).
- **patient_test**: Tabela łącząca (relacja M:N między pacjentami a badaniami).
- **results**: Wyniki analiz (relacja 1:N z badaniami).

---

## Wyniki zapytań SQL (Zadanie 4f)

### Zapytanie 4c.ii: Testy z więcej niż 30 pacjentami
**Zapytanie:**
```sql
SELECT t.test_type,
    -> COUNT(DISTINCT p.patient_id) AS liczba_pacjentow
    -> FROM patients p
    -> JOIN samples s ON p.patient_id = s.patient_id
    -> JOIN tests t ON s.sample_id = t.sample_id
    -> GROUP BY t.test_type
    -> HAVING COUNT(DISTINCT p.patient_id) > 30;
+-----------+------------------+
| test_type | liczba_pacjentow |
+-----------+------------------+
| SNP Array |               31 |
+-----------+------------------+

---

##Zapytanie 4c.iii
**Srednia liczba wariantow na test**

```md 
###Zapytanie 4c.iii:Srednia liczba wariantow dla kazdego testu 

```sql
SELECT t.test_type, AVG(v.variant_count) AS avg_variants
    -> FROM (
    -> SELECT test_id,COUNT(*) AS variant_count
    -> FROM results
    -> GROUP BY test_id
    -> ) v
    -> JOIN tests t ON v.test_id = t.test_id
    -> GROUP BY t.test_type;
+-----------+--------------+
| test_type | avg_variants |
+-----------+--------------+
| SNP Array |       3.0000 |
| NGS-panel |       3.6857 |
| WES       |       3.5294 |
| WGS       |       3.6071 |
+-----------+--------------+
