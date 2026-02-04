# {PROJECT_NAME} Network Framework

**Vexstorm Studios — Network Architecture Template (OPTIONAL)**
**©2026 Vexstorm Studios – All Rights Reserved**

---

> **⚠️ THIS DOCUMENT IS OPTIONAL**
> This document is only required for projects that include networking functionality.
> If your project does not require networking, this document can be omitted.

---

## Purpose

This document explains the **network framework** underlying {PROJECT_NAME}'s architecture. It covers network abstractions, connection management, and multiplayer architecture.

---

## Table of Contents

1. [Executive Summary](#1-executive-summary)
2. [Network Architecture](#2-network-architecture)
3. [Provider Interface](#3-provider-interface)
4. [Connection Lifecycle](#4-connection-lifecycle)
5. [Architecture Examples](#5-architecture-examples)

---

## 1. Executive Summary

### What This Document Covers

- How {PROJECT_NAME} abstracts network backends
- Connection modes (Client-Server, Host, Dedicated Server)
- Network provider interface requirements
- Connection lifecycle and events

### Core Principle

{Describe your networking philosophy, e.g., "agnostic middleware" or "direct integration"}

---

## 2. Network Architecture

### Architecture Diagram

```
┌─────────────────────────────────────────────────────────────────────────┐
│                           YOUR GAME LOGIC                                │
│                    (Uses {PROJECT_NAME} APIs only)                       │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│                        {PROJECT_NAME} MIDDLEWARE                         │
│         ┌─────────────────────────────────────────────┐                  │
│         │              INetworkProvider               │                  │
│         │           (Network Abstraction)             │                  │
│         └─────────────────────────────────────────────┘                  │
│                                                                          │
├─────────────────────────────────────────────────────────────────────────┤
│              NETWORK BACKEND (FishNet / Mirror / etc.)                   │
└─────────────────────────────────────────────────────────────────────────┘
```

### Supported Modes

| Mode | Description |
|------|-------------|
| **Client** | Connects to a remote server |
| **Server** | Headless server, no local player |
| **Host** | Server + Client on same machine |

---

## 3. Provider Interface

### INetworkProvider Interface

```csharp
public interface INetworkProvider
{
    // Connection State
    bool IsConnected { get; }
    bool IsServer { get; }
    bool IsClient { get; }
    bool IsHost { get; }
    int LocalClientId { get; }
    
    // Connection Management
    void StartServer();
    void StartClient(string address, int port);
    void StartHost();
    void StopServer();
    void StopClient();
    
    // Events
    event Action OnServerStarted;
    event Action OnServerStopped;
    event Action<int> OnClientConnected;
    event Action<int> OnClientDisconnected;
    event Action OnConnectionFailed;
}
```

---

## 4. Connection Lifecycle

### Client Connection Flow

```
1. Client calls StartClient(address, port)
2. Network backend attempts connection
3. On success: OnClientConnected fires
4. On failure: OnConnectionFailed fires
5. Client calls StopClient() to disconnect
6. OnClientDisconnected fires
```

### Server Lifecycle

```
1. Server calls StartServer()
2. OnServerStarted fires
3. Clients connect → OnClientConnected(clientId)
4. Clients disconnect → OnClientDisconnected(clientId)
5. Server calls StopServer()
6. OnServerStopped fires
```

---

## 5. Architecture Examples

### Basic Client-Server

```csharp
// Start server
NetworkManager.Instance.StartServer();

// Client connects
NetworkManager.Instance.StartClient("127.0.0.1", 7777);
```

### Host Mode

```csharp
// Start as host (server + client)
NetworkManager.Instance.StartHost();
```

---

## Template Usage

### When Required

- Project includes multiplayer functionality
- Project uses network abstraction layers
- Project integrates with external network backends

### When Optional

- Single-player only projects
- Local-only applications

---

**Template Version**: 4.0
**Framework**: Vexstorm Pattern Framework v2
**©2026 Vexstorm Studios – All Rights Reserved**
