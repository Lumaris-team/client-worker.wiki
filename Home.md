# Lumaris Server Code

## Overview

This repository contains the server code for **lumaris.fr.eu.org**, an intelligent educational platform for French students. The code is automatically assigned to Cloudflare accounts when users create the site.

## What is Lumaris?

Lumaris provides:
- **School Management**: ÉcoleDirecte integration for grades, homework, and timetable
- **AI Assistant**: AI-powered tutoring and homework help
- **Workspace**: File management, study notes, and organizational tools
- **Customization**: Personalized interface with extensive options

## Technologies

- **Cloudflare Workers**: Serverless edge computing
- **Workers AI**: AI/ML model inference
- **D1 Database**: SQLite-compatible database
- **Supabase**: Authentication and user management
- **MEGA.nz**: Cloud storage integration

## ⚠️ Important Warning

**Any modification of this code will result in your account no longer being officially accessible on Lumaris.**

If you modify the server code:
- ❌ Your instance will no longer be supported by the official Lumaris platform
- ❌ You must handle all deployment and maintenance yourself
- ❌ No official support will be provided
- ❌ You need to manage your own domain and hosting
- ❌ Complete autonomy required for all technical aspects

## Documentation

Detailed technical documentation is available in the repository README files:
- [Main README](../README.md)
- [Source Code](../src/README.md)
- [Frontend](../src/frontend/README.md)
- [Backend](../src/backend/README.md)

## Quick Start

The site is already functional at **lumaris.fr.eu.org**. No setup required for basic usage.

For code modifications:
```bash
npm install
wrangler dev
wrangler deploy
```

## License

MIT License - You are free to modify and adapt the code.