Here is a list of CLIs we can roll-out for Chainkit as an overlay on top of the [SIFT Saltstack Repo](https://github.com/teamdfir/sift-saltstack).

# Installation

```bash
npm install sift-cli
sift-cli --install
cd /srv/salt/sift
git clone https://github.com/chainkit/sift_ck
```

# Register-File

```bash
salt machine sift.sift_ck.register_file /etc/passwd 
```

# Verify-File

```bash
salt machine sift.sift_ck.verify_file /etc/passwd 1234
```

# Register-Hash

```bash
salt machine sift.sift_ck.register a60456391925d243d18e42aafefa74cf
```

# Verify-Hash

```bash
salt machine sift.sift_ck.verify a60456391925d243d18e42aafefa74cf 1234 
```

# Verify-Playbook

```bash
salt machine sift.sift_ck.verify_and_apply cmd.run 'ls /'
```