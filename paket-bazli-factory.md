# TypeScript’te paket bazlı Factory

Her npm paketi kendi nesnelerini oluşturur. Common ortak davranışı tanımlar. EC ve ARK farklı davranışları kendi paketlerinde geliştirir ve bağımlılıkları ilgili platformun factory’lerine bağlar. Uygulama, ihtiyaç duyduğu paketi doğrudan kullanabilir.

## Üç repository’nin sorumlulukları

| Repository | Paketler ve görevleri |
| --- | --- |
| common-repository | factory-base ve ortak teknik modüller |
| ec-repository | EC sınıfları ve EC bağımlılıklarını seçen factory’ler |
| ark-repository | ARK sınıfları ve ARK bağımlılıklarını seçen factory’ler |

Her repository içinde paketler `packages/<paket>/src` altında yer alır. Örneğin Logger paketinde `Logger.ts`, `LoggerFactory.ts` ve dışa aktarımları toplayan `index.ts` bulunur. Aşağıdaki kodlar okunabilirlik için paket başına tek blokta gösterilmiştir.

## Örnek bağımlılık ağı

Tablo, sınıfların hangi platformda özelleştiğini gösterir. Common sütunundaki tüm sınıflar varsayılan davranışı sağlar. Bir platform Common sınıfını kullansa bile alt bağımlılıkları seçmek için kendi factory’sine ihtiyaç duyabilir.

| Modül | Doğrudan bağımlılıklar | EC | ARK |
| --- | --- | --- | --- |
| Logger | Yok | EcLogger | Common |
| Storage | Logger | Common | ArkStorage |
| HttpClient | Logger, Storage | Common | ArkHttpClient |
| Authentication | HttpClient, Logger | EcAuthentication | Common |
| Router | Authentication, Logger | Common | Common |

## Tasarım sınırı

`@common/factory-base` hiçbir teknik modülü import etmez. Her factory yalnızca kendi paketinin doğrudan bağımlılıklarını bilir. Böylece tüm paketleri yükleyen merkezi bir factory gerekmez. Platform seçimi EC ve ARK paketlerinde yapılır, Common içinde platform koşulu bulunmaz.

Örnekte Authentication depolamaya HttpClient üzerinden erişir. Router, bağımlılık ağının bir üst katmana nasıl genişlediğini göstermek için eklenmiştir.

---
# Ortak yaşam döngüsü ve Logger

## @common/factory-base

Her factory kendi önbelleğini tutar. `getInstance()` ilk çağrıda nesneyi oluşturur. `create()` her çağrıda yeni nesne üretir ve önbellekteki nesneyi korur.

```typescript
export abstract class BaseFactory<T extends object> {
  private instance?: T;

  protected abstract build(): T;

  public create(): T {
    return this.build();
  }

  public getInstance(): T {
    return this.instance ??= this.build();
  }
}
```

## @common/logger

Logger bağımlılığı olmayan en basit pakettir. Paket hem genişletilebilir sınıfları hem de tüketicilerin paylaşacağı factory nesnesini dışa açar.

```typescript
import { BaseFactory } from '@common/factory-base';

export class Logger {
  info(message: string) { console.info(message); }
  error(message: string) { console.error(message); }
}

export class LoggerFactory extends BaseFactory<Logger> {
  protected override build(): Logger {
    return new Logger();
  }
}

export const loggerFactory = new LoggerFactory();
```

## Nesne kimliği

```typescript
import { loggerFactory } from '@common/logger';

const a = loggerFactory.getInstance();
const b = loggerFactory.getInstance();
const c = loggerFactory.create();
const d = loggerFactory.create();

console.assert(a === b && a !== c && c !== d);
```

Singleton kapsamını factory nesnesi belirler. İkinci bir `new LoggerFactory()` çağrısı ayrı bir önbellek oluşturur.

---
# Storage ve HttpClient

## @common/storage

Storage, Logger’ı constructor üzerinden alır. Factory içindeki `getLoggerFactory()` metodunu platform paketleri değiştirebilir.

```typescript
import { BaseFactory } from '@common/factory-base';
import { loggerFactory, type Logger } from '@common/logger';

export class Storage {
  constructor(protected readonly logger: Logger) {}

  get(key: string) {
    this.logger.info('Reading ' + key);
    return localStorage.getItem(key);
  }

  set(key: string, value: string) {
    this.logger.info('Writing ' + key);
    localStorage.setItem(key, value);
  }
}

export class StorageFactory extends BaseFactory<Storage> {
  protected getLoggerFactory() { return loggerFactory; }

  protected override build(): Storage {
    return new Storage(this.getLoggerFactory().getInstance());
  }
}

export const storageFactory = new StorageFactory();
```

## @common/http-client

HttpClient iki bağımlılık kullanır. Örnek, tarayıcıda çalışan basit bir GET isteği üzerinden nesnelerin iş birliğini gösterir.

```typescript
import { BaseFactory } from '@common/factory-base';
import { loggerFactory, type Logger } from '@common/logger';
import { storageFactory, type Storage } from '@common/storage';

export class HttpClient {
  constructor(
    protected readonly logger: Logger,
    protected readonly storage: Storage
  ) {}

  async get(url: string): Promise<Response> {
    this.logger.info('GET ' + url);
    const token = this.storage.get('token');
    return fetch(url, {
      headers: token ? { Authorization: 'Bearer ' + token } : {}
    });
  }
}
```

---
# Common bağımlılıklarının bağlanması

## @common/http-client · devam

Bu bölüm önceki sayfadaki HttpClient ile aynı modüle aittir. İki bağımlılık da kendi factory’sinin paylaşılan örneğini kullanır.

```typescript
export class HttpClientFactory extends BaseFactory<HttpClient> {
  protected getLoggerFactory() { return loggerFactory; }
  protected getStorageFactory() { return storageFactory; }

  protected override build(): HttpClient {
    return new HttpClient(
      this.getLoggerFactory().getInstance(),
      this.getStorageFactory().getInstance()
    );
  }
}

export const httpClientFactory = new HttpClientFactory();
```

## @common/authentication

```typescript
import { BaseFactory } from '@common/factory-base';
import { httpClientFactory, type HttpClient } from '@common/http-client';
import { loggerFactory, type Logger } from '@common/logger';

export class Authentication {
  constructor(
    protected readonly httpClient: HttpClient,
    protected readonly logger: Logger
  ) {}

  async getUser(): Promise<Response> {
    this.logger.info('Fetching user');
    return this.httpClient.get('/user');
  }
}

export class AuthenticationFactory extends BaseFactory<Authentication> {
  protected getHttpClientFactory() { return httpClientFactory; }
  protected getLoggerFactory() { return loggerFactory; }

  protected override build(): Authentication {
    return new Authentication(
      this.getHttpClientFactory().getInstance(),
      this.getLoggerFactory().getInstance()
    );
  }
}

export const authenticationFactory = new AuthenticationFactory();
```

`this` üzerinden yapılan çağrılar aynı factory nesnesindeki override’ları kullanır. Ayrı bir factory nesnesine geçildiğinde o nesnenin kendi metotları çalışır.

---
# EC paketlerinde özelleştirme

## @ec/logger

EC log mesajlarına kanal bilgisini ekler. LoggerFactory’den gelen `create()` ve `getInstance()` metotları EC sınıfını oluşturmak için aynı `build()` metodunu kullanır.

```typescript
import { Logger, LoggerFactory } from '@common/logger';

export class EcLogger extends Logger {
  override info(message: string) {
    super.info('[EC] ' + message);
  }

  override error(message: string) {
    super.error('[EC] ' + message);
    // EC monitoring entegrasyonu burada yapılabilir.
  }
}

export class EcLoggerFactory extends LoggerFactory {
  protected override build(): EcLogger {
    return new EcLogger();
  }
}

export const loggerFactory = new EcLoggerFactory();
```

## @ec/storage

Storage sınıfı değişmez. EC factory’si yalnızca Logger seçimini değiştirir.

```typescript
import { StorageFactory } from '@common/storage';
import { loggerFactory } from '@ec/logger';

export class EcStorageFactory extends StorageFactory {
  protected override getLoggerFactory() { return loggerFactory; }
}

export const storageFactory = new EcStorageFactory();
export { Storage } from '@common/storage';
```

## @ec/http-client

Hem doğrudan hem de Storage üzerinden yapılan log çağrıları EC Logger’a ulaşmalıdır. Bu nedenle iki bağımlılık da EC paketlerine bağlanır.

```typescript
import { HttpClientFactory } from '@common/http-client';
import { loggerFactory } from '@ec/logger';
import { storageFactory } from '@ec/storage';

export class EcHttpClientFactory extends HttpClientFactory {
  protected override getLoggerFactory() { return loggerFactory; }
  protected override getStorageFactory() { return storageFactory; }
}

export const httpClientFactory = new EcHttpClientFactory();
export { HttpClient } from '@common/http-client';
```

---
# EC Authentication ve çağrı akışı

## @ec/authentication

EC kendi kullanıcı sorgusuna ek bir log satırı koyar. Ortak sorgu davranışını `super.getUser()` ile korur.

```typescript
import { Authentication, AuthenticationFactory }
  from '@common/authentication';
import { httpClientFactory } from '@ec/http-client';
import { loggerFactory } from '@ec/logger';

export class EcAuthentication extends Authentication {
  override async getUser(): Promise<Response> {
    this.logger.info('EC user requested');
    return super.getUser();
  }
}

export class EcAuthenticationFactory extends AuthenticationFactory {
  protected override getHttpClientFactory() { return httpClientFactory; }
  protected override getLoggerFactory() { return loggerFactory; }

  protected override build(): EcAuthentication {
    return new EcAuthentication(
      this.getHttpClientFactory().getInstance(),
      this.getLoggerFactory().getInstance()
    );
  }
}

export const authenticationFactory = new EcAuthenticationFactory();
```

## Uygulama kodu

```typescript
import { authenticationFactory } from '@ec/authentication';

const authentication = authenticationFactory.getInstance();
await authentication.getUser();
```

## Çalışma anında seçilen nesneler

| Çağrıyı yapan | Kullanılan nesneler |
| --- | --- |
| EC uygulaması | EcAuthentication |
| EcAuthentication | Common HttpClient ve EcLogger |
| Common HttpClient | Common Storage ve aynı EcLogger |
| Common Storage | Aynı EcLogger |

Üç modül de aynı `@ec/logger` dışa aktarımını kullandığında loglar aynı nesneye ulaşır. ARK tarafında aynı adımlar izlenir. Örnekte ARK kendi Storage ve HttpClient sınıflarını seçer, Logger için Common factory’sini kullanabilir.

---
# Singleton ve yeni instance kullanımı

## Aynı bağımlılıkları paylaşan nesneler

```typescript
import { authenticationFactory } from '@ec/authentication';

const auth1 = authenticationFactory.getInstance();
const auth2 = authenticationFactory.getInstance();
const auth3 = authenticationFactory.create();
const auth4 = authenticationFactory.create();

console.assert(auth1 === auth2);
console.assert(auth1 !== auth3 && auth3 !== auth4);
```

| Çağrı | Authentication | HttpClient | Logger |
| --- | --- | --- | --- |
| getInstance() | Paylaşılan | Paylaşılan | Paylaşılan |
| create() | Yeni | Paylaşılan | Paylaşılan |
| create() tekrar | Bir tane daha | Paylaşılan | Paylaşılan |

Yeni bir Authentication oluşturmak alt nesneleri otomatik olarak yenilemez. Her factory, bağımlılıklarını nasıl alacağını kendisi belirler.

## Her Authentication için ayrı HttpClient

EC factory’sindeki `build()` metodunu aşağıdakiyle değiştirirsen her yeni EcAuthentication kendi HttpClient nesnesini alır. Logger ve Storage paylaşılmaya devam eder.

```typescript
protected override build(): EcAuthentication {
  return new EcAuthentication(
    this.getHttpClientFactory().create(),
    this.getLoggerFactory().getInstance()
  );
}
```

## Eski import biçimini koruma

Factory ayrı bir dosyadaysa `@ec/logger` paketinin `index.ts` dosyası eski kullanıcılar için doğrudan bir Logger nesnesi de sunabilir.

```typescript
import { loggerFactory } from './EcLoggerFactory';

export { loggerFactory };
export { EcLogger } from './EcLogger';
export const logger = loggerFactory.getInstance();
```

```typescript
import { logger, loggerFactory } from '@ec/logger';

logger.info('Hello');
console.assert(logger === loggerFactory.getInstance());
console.assert(logger !== loggerFactory.create());
```

Doğrudan `logger` dışa aktarımı, modül değerlendirilirken nesneyi oluşturur. İlk kullanıma kadar beklemek istiyorsan yalnızca factory’yi dışa aç.

---
# Paketleme ve bakım maliyeti

## @ec/http-client için örnek package.json

```json
{
  "name": "@ec/http-client",
  "version": "1.0.0",
  "dependencies": {
    "@common/http-client": "^1.0.0"
  },
  "peerDependencies": {
    "@ec/logger": "^1.0.0",
    "@ec/storage": "^1.0.0"
  }
}
```

Sürümler örnektir. Paylaşılan paketlerin uyumlu sürümlerini seç ve kütüphane derlemesinde hangi bağımlılıkların external kalacağını belirle. `peerDependencies` tek başına aynı nesnenin kullanılacağını garanti etmez.

Module Federation kullanılıyorsa host ve remote tarafındaki shared ve singleton ayarlarını birlikte kontrol et. Aynı modülün iki ayrı kopyası yüklenirse iki ayrı factory ve iki önbellek oluşabilir.

## Sadece Logger değiştiğinde

EC’nin yalnızca Logger’ı özelleştirdiğini düşün. Storage kendi Common Logger importunu kullanıyorsa HttpClient’ın EC Logger kullanması tek başına yeterli olmaz. Storage, HttpClient, Authentication ve Router için de platform seçimini ileten factory’ler gerekebilir.

## İki seçeneğin karşılaştırması

| Ölçüt | Paket bazlı Factory | Factory + Registry |
| --- | --- | --- |
| Bağımsız paketler | Destekler | Destekler |
| Singleton ve yeni nesne | Factory yönetir | Factory yönetir |
| Common’ın platform bilgisi | Gerekmez | Gerekmez |
| Alt bağımlılık seçimi | Metot override | Kapsamdaki kayıt |
| Değişmeyen ara paketler | Ek factory gerekebilir | Ortak factory yeterli olabilir |
| Başlangıç işlemi | Statik importlar | Kayıtların hazırlanması |
| Bağımlılığı izleme | Import ve metotlar | Kayıt ve varsayılan seçim |

Az sayıda bağlantı değişiyorsa açık factory metotları kolay izlenir. Aynı platform seçimini birçok ara pakette tekrarlıyorsan Registry bakım yükünü azaltabilir. Bunun için Common factory’lerinin aynı kayıt kapsamını kullanması, kayıtların ilk nesne oluşmadan tamamlanması ve platform önbelleklerinin ayrılması gerekir.
