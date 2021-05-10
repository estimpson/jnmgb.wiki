# Initial setup

1. Create a new repository on GitHub for master project (this project, jnmgb).
2. Create a new repository on GitHub for the node portion of master project (jnmg).
3. Create a new repository on GitHub for the Blazor WASM portion of master project (jnmgb-wasm).
4. Clone the master repository locally.
```console
git clone https://githib.com/estimpson/jnmgb
```
5. In local repository, create new Nest API.
```console
cd jnmgb
nest new api
```
> Note that `nest new` creates target as a git repository.
6. Set the remote for `api` to GitHub repository for the node portion (jnmg).
```console
cd api
git remote add origin https://github.com/estimpson/jnmg.git
git branch -M main
git push -u origin main
git add -A
git commit -m "nest new"
git push
```
7. Add submodule `api` to the master repository.
```console
cd ..\
git submodule add https://github.com/estimpson/jnmg api
git commit -m "nest new api"
git push
```
8. Create Blazor WAMS client.
```console
mkdir client
cd client
dotnet new blazorwasm
dotnet new gitignore
```
9. Set the remote for `client` to GitHub repository for the client portion (jnmgb-wasm).
```console
git remote add origin https://github.com/estimpson/jnmgb-wasm.git
git branch -M main
git push -u origin main
git add -A
git commit -m "dotnet new blazorwasm"
git push
```
10. Add submodule `client` to the master repository.
```console
cd ..\
git submodule add https://github.com/estimpson/jnmgb-wasm client
git commit -m "dotnet new blazorwasm"
git push
```
# Connect API to MongoDB (via Mongoose)
1. Setup a MongoDB instance on Atlas.
2. Load Mongoose dependencies in Nest.
```console
cd api
npm i @nestjs/mongoose mongoose
npm i --save-dev @types/mongoose
```
3. Edit `tsconfig.json` file to skip checks on libraries.
```diff json
+ "skipLibCheck": true
```
4. Load Configuration dependencies in Nest to store secrets in dotenv file.
```console
npm i @nestjs/config
```
5. Create dotenv file (.env) in api root folder and defined connection variables.
```console
DATABASE_HOST=xxxx.mongodb.net
DATABASE_USER=xxxx
DATABASE_PASS=xxxx
DATABASE_DB=xxxx
```
6. Edit app.module.ts to enable dotenv config and connect to MongoDB via Mongoose.
```js
imports: [
  ConfigModule.forRoot(),
    MongooseModule.forRoot(
      `mongodb+srv://${process.env.DATABASE_USER}:${process.env.DATABASE_PASS}@${process.env.DATABASE_HOST}/${process.env.DATABASE_DB}`,
  ),
],
```
# Setup Glitcheroo deployment of API
1. Create glitch project
2. In glitch project, open the console and enter the following command
```console
$ npx glitcheroo setup-target
```
3. Copy the git repository url of the glitch project to the clipboard.
4. In the local API folder, run the following command
```console
C:\...\jnmgb\api>npx glitcheroo deploy
```
5. Paste the git url when prompted.

# Define base `User` module and authentication service.
1. Create `User` module.
```console
C:\...\jnmgb\api\app\nest g module user
```
2. Define `User`, `UserDocument`, and `UserSchema` in `C:\...\jnmgb\api\app\user\entities.
```ts
// user.model.ts

import { Prop, Schema, SchemaFactory } from '@nestjs/mongoose';
import { Document, Schema as MongooseSchema } from 'mongoose';

@Schema()
export class User {
  _id: MongooseSchema.Types.ObjectId;

  @Prop()
  name: string;

  @Prop()
  email: string;

  @Prop()
  password: string;

  @Prop()
  roles: [string];
}

export type UserDocument = User & Document;

export const UserSchema = SchemaFactory.createForClass(User);
```
3. Create `User` service.
```console
C:\...\jnmgb\api\app\user\nest g service user --flat
```
4. Create DTOs for passing data to `User` service in `C:\...\jnmgb\api\app\user\dto`.
```ts
// user.dto.ts

// data required for login
export class LoginUserDto {
  email: string;
  password: string;
}

// data required to create new user
export class CreateUserDto {
  name: string;
  email: string;
  password: string;
}

// data required to change a user's password
export class UpdatePasswordUserDto {
  email: string;
  password: string;
}
```
5. Define stubs for `User` service functionality.
```ts
// user.service.ts

import { Injectable } from '@nestjs/common';
import { InjectModel } from '@nestjs/mongoose';
import { Model } from 'mongoose';
import {
  CreateUserDto,
  LoginUserDto,
  UpdatePasswordUserDto,
} from './dto/user.dto';
import { User, UserDocument } from './entities/user.model';

@Injectable()
export class UserService {
  constructor(@InjectModel(User.name) private userModel: Model<UserDocument>) {}

  // Register a new user
  register(
    payload: CreateUserDto,
  ): { success: boolean; message: string; user: User } {
    if (!payload) {
      return {
        success: false,
        message: `User credentials required to create a login`,
        user: null,
      };
    }
    if (!payload.name) {
      return {
        success: false,
        message: `User's name is required to create a login`,
        user: null,
      };
    }
    if (!payload.email) {
      return {
        success: false,
        message: `User's email is required to create a login`,
        user: null,
      };
    }
    if (!payload.password) {
      return {
        success: false,
        message: `User's password is required to create a login`,
        user: null,
      };
    }
    return {
      success: true,
      message: '(Maybe okay) Not yet implemented',
      user: {
        _id: null,
        name: payload.name,
        email: payload.email,
        password: 'omitted',
        roles: null,
      },
    };
  }

  // Log in with credentials
  login(payload: LoginUserDto): { success: boolean; message: string } {
    if (!payload) {
      return { success: false, message: `User credentials required to login` };
    }
    if (!payload.email) {
      return { success: false, message: `User's email is required to login` };
    }
    if (!payload.password) {
      return {
        success: false,
        message: `User's password is required to login`,
      };
    }
    return { success: true, message: '(Maybe okay) Not yet implemented' };
  }

  // Reset a password
  resetPassword(
    payload: UpdatePasswordUserDto,
  ): { success: boolean; message: string } {
    return { success: false, message: 'Not yet implemented' };
  }
}

```
6. Import the Mongoose `User` model to the `User` module.
```ts
// user.module.ts

import { Module } from '@nestjs/common';
import { MongooseModule } from '@nestjs/mongoose';
import { User, UserSchema } from './entities/user.model';
import { UserService } from './user.service';

@Module({
  imports: [
    MongooseModule.forFeature([{ name: User.name, schema: UserSchema }]),
  ],
  providers: [UserService],
})
export class UserModule {}
```

# Begin unit testing
1. Add testing framework support
```console
npm i --save-dev @nestjs/testing
```
2. Run `test:watch` (uses same port as dev server, so the dev server must be stopped first).
```console
npm run test:watch
```
3. Define unit tests for the `User` service
```ts
// user.service.spec.ts

import { Model } from 'mongoose';
import { LoginUserDto } from './dto/user.dto';
import { UserDocument } from './entities/user.model';
import { UserService } from './user.service';

describe('UserService', () => {
  let userModel: Model<UserDocument>;
  let service: UserService;

  beforeEach(async () => {
    service = new UserService(userModel);
  });

  it('should be defined', () => {
    expect(service).toBeDefined();
  });

  describe('UserService.login', () => {
    it('should allow a registered user to login', async () => {
      const user: LoginUserDto = {
        email: 'admin@test.com',
        password: 'xyz123',
      };

      const result = await service.login(user);
      expect(result.success).toBe(true);
    });

    it('should fail if no credentials are passed', async () => {
      const result = await service.login(null);
      expect(result.success).toBe(false);
      expect(result.message).toBeTruthy();
    });

    it('should fail if no email is passed', async () => {
      const user: LoginUserDto = {
        email: null,
        password: 'xyz123',
      };

      const result = await service.login(user);
      expect(result.success).toBe(false);
      expect(result.message).toBeTruthy();
    });

    it('should fail if no password are passed', async () => {
      const user: LoginUserDto = {
        email: 'admin@test.com',
        password: null,
      };

      const result = await service.login(user);
      expect(result.success).toBe(false);
      expect(result.message).toBeTruthy();
    });
  });

  describe('UserService.login', () => {
    it.todo('should allow admin to register a new user');
  });

  describe('UserService.login', () => {
    it.todo('should allow admin to reset a user password');
  });
});
```
