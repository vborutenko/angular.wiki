* For every lazy loaded module angular creates injector which is inherited from parent injector
`import { Injectable } from '@angular/core';
import { UserModule } from './user.module';

@Injectable({
  providedIn: UserModule,
})
export class UserService {
}`
