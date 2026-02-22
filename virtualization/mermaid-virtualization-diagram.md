# Virtualization Diagram (Mermaid)

```mermaid
graph TD
    Tower[Future Tower Hypervisor]
    Wazuh[Wazuh Server]
    Prom[Prometheus]
    Graf[Grafana]
    WinSrv[Windows Server]
    DebSrv[Debian Servers]
    pfSense[pfSense VM]
    Docker[Docker Containers]
    AI[AI Inference Node]

    Tower --> Wazuh
    Tower --> Prom
    Tower --> Graf
    Tower --> WinSrv
    Tower --> DebSrv
    Tower --> pfSense
    Tower --> Docker
    Tower --> AI
