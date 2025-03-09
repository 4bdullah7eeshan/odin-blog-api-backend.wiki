# Project Structure

Here is a bird eye view of the folders and files

```
├── LICENSE
├── README.md
├── app.js
├── config/
│   └── index.js
├── controllers/
│   ├── commentControllers.js
│   ├── postControllers.js
│   └── userControllers.js
├── errors/
│   ├── CustomBadGatewayError.js
│   ├── CustomBadRequestError.js
│   ├── CustomConflictError.js
│   ├── CustomForbiddenError.js
│   ├── CustomInternalServerError.js
│   ├── CustomNotFoundError.js
│   ├── CustomServiceUnavailbleError.js
│   └── CustomUnauthorizedError.js
├── main.js
├── middlewares/
│   ├── handleValidationErrors.js
│   └── verifyJwtToken.js
├── package-lock.json
├── package.json
├── prisma/
│   ├── client.js
│   ├── migrations/
│   │   ├── 20250305223442_init/
│   │   │   └── migration.sql
│   │   ├── ...
│   │   │   └── migration.sql
│   │   └── migration_lock.toml
│   └── schema.prisma
├── routes/
│   ├── index.js
│   ├── postRouters.js
│   └── userRouters.js
├── tests/
│   ├── postRouters.test.js
│   └── userRouters.test.js
└── validators/
    ├── commentValidators.js
    ├── postValidators.js
    └── userValidators.js
```

## Notes

The above diagram was created using the `tree` utility on Linux.

To generate one for yourself, first install it, navigate to the root of whatever directory you want to generate for and run the following command:

```bash
tree -I 'node_modules|.git|dist|.vscode|coverage'
```

This command does not show directories and its content listed.

Also, had to manually place `/` at the end of directory names.
