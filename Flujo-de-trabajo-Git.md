# Flujo de trabajo Git

## 1. Clonar el repositorio

```bash
git clone https://github.com/puentes-de-saber/ong-puentes-de-saber.git
```

## 2. Configurar tu identidad en el repositorio

Antes de hacer cualquier commit, configurá tu email y nombre **local** 
(sin --global para no afectar otros repositorios):

```bash
cd ong-puentes-de-saber
git config user.email "tu-email-de-github@ejemplo.com"
git config user.name "Tu Nombre"
```

> Esto es importante para que tus commits aparezcan con tu avatar en GitHub.

## 3. Crear tu branch

Siempre crear el branch desde `develop`:

```bash
git checkout develop
git pull origin develop
git checkout -b feature/nombre-pagina
```

## 4. Trabajar y commitear

```bash
git add .
git commit -m "feat: descripción del cambio closes #N"
```

Consultá las convenciones de commits en el [CONTRIBUTING.md](../blob/main/CONTRIBUTING.md).

## 5. Subir el branch

```bash
git push origin feature/nombre-pagina
```

## 5. Crear el Pull Request

- Ir a GitHub → Pull Requests → New Pull Request
- Base: `develop` ← Compare: `feature/nombre-pagina`
- Asignar revisor
- Referenciar el issue correspondiente