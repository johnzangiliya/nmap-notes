# nmap-notes
Network scanning notes using Nmap.

# Nmap Notes

## What is Nmap?

Nmap (Network Mapper) is a tool used to discover hosts, open ports, and services on a network.

---

## Why Learn Nmap?

- Discover devices.
- Find open ports.
- Identify services.
- Perform security assessments.

---

## Commands I've Used

### Scan a host

```bash
nmap <IP_ADDRESS>
```

### Service detection

```bash
nmap -sV <IP_ADDRESS>
```

### OS detection

```bash
nmap -O <IP_ADDRESS>
```

---

## Ports I Have Learned

22 → SSH

80 → HTTP

443 → HTTPS

3389 → Remote Desktop (RDP)

---

## What I Learned

- Open ports can reveal running services.
- Services can help identify attack surfaces.
- Nmap is one of the first tools used during reconnaissance.

---

## Goal

Become proficient in reconnaissance and network enumeration.
