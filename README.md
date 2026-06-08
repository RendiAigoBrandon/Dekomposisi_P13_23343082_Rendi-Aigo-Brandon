## Design Patterns: MVC, MVVM, dan Clean Architecture di Flutter

### Identitas

| Keterangan         | Isi                                                           |
| ------------------ | ------------------------------------------------------------- |
| Nama               | Rendi Aigo Brandon                                                  |
| NIM                | 23343082                                                           |
| Mata Kuliah        | Mobile Programming Lanjutan                                   |
| Pertemuan          | 13                                                            |
| Topik              | Design Patterns: MVC, MVVM, dan Clean Architecture di Flutter |
| Format Dokumentasi | GitHub README.md                                              |

---

## Daftar Isi

1. [Pendahuluan](#pendahuluan)
2. [Dekomposisi Fitur Login dan Autentikasi dalam Clean Architecture](#1-dekomposisi-fitur-login-dan-autentikasi-dalam-clean-architecture)
3. [Dekomposisi Pekerjaan Tim dalam Proyek MVVM dengan 4 Developer](#2-dekomposisi-pekerjaan-tim-dalam-proyek-mvvm-dengan-4-developer)
4. [Daftar File Fitur Daftar Produk dengan Clean Architecture + BLoC](#3-daftar-file-fitur-daftar-produk-dengan-clean-architecture--bloc)
5. [Kesimpulan](#kesimpulan)

---

## Pendahuluan

Dalam pengembangan aplikasi Flutter, penggunaan design pattern sangat penting agar kode lebih rapi, mudah dipelihara, mudah diuji, dan dapat dikembangkan dalam jangka panjang. Jika semua logika aplikasi ditulis langsung di dalam widget, maka kode akan sulit dibaca dan sulit diperbaiki ketika fitur bertambah. Oleh karena itu, arsitektur seperti MVC, MVVM, dan Clean Architecture digunakan untuk memisahkan tanggung jawab setiap bagian aplikasi.

Pada tugas ini, fokus pembahasan diarahkan pada tiga hal utama. Pertama, mendekomposisi fitur **Login dan Autentikasi** menggunakan pendekatan Clean Architecture. Kedua, membagi pekerjaan tim dalam proyek **MVVM** yang dikerjakan oleh 4 developer. Ketiga, menyusun daftar file yang diperlukan untuk fitur **Daftar Produk** menggunakan **Clean Architecture + BLoC**.

---

# 1. Dekomposisi Fitur Login dan Autentikasi dalam Clean Architecture

## 1.1 Gambaran Umum Clean Architecture

Clean Architecture membagi aplikasi ke dalam beberapa lapisan utama, yaitu:

| Layer              | Isi                                             | Tanggung Jawab                                                             |
| ------------------ | ----------------------------------------------- | -------------------------------------------------------------------------- |
| Presentation Layer | Pages, Widgets, BLoC/ViewModel, State           | Menampilkan UI dan mengelola interaksi pengguna                            |
| Domain Layer       | Entities, Use Cases, Repository Interface       | Menyimpan aturan bisnis inti aplikasi                                      |
| Data Layer         | Models, Data Sources, Repository Implementation | Mengambil dan menyimpan data dari API, database lokal, atau secure storage |

Prinsip penting dalam Clean Architecture adalah **Dependency Rule**, yaitu dependency hanya boleh mengarah ke dalam. Artinya, **Domain Layer tidak boleh bergantung pada Presentation Layer atau Data Layer**. Dengan begitu, logika bisnis tetap bersih, mudah diuji, dan tidak terikat pada framework atau library tertentu.

---

## 1.2 Entity yang Terlibat dalam Fitur Login dan Autentikasi

Entity adalah representasi data inti yang berada di Domain Layer. Entity tidak boleh bergantung pada Flutter Widget, API response, database, atau library eksternal.

### Daftar Entity

| No | Entity                  | Fungsi                                                                           |
| -- | ----------------------- | -------------------------------------------------------------------------------- |
| 1  | `UserEntity`            | Merepresentasikan data utama pengguna seperti id, nama, email, dan role          |
| 2  | `LoginCredentialEntity` | Merepresentasikan data input login seperti email dan password                    |
| 3  | `AuthTokenEntity`       | Menyimpan access token, refresh token, dan masa berlaku token                    |
| 4  | `AuthStatusEntity`      | Menyimpan status autentikasi pengguna, seperti login, logout, atau token expired |

---

## 1.3 Contoh Entity

### `user_entity.dart`

```dart
class UserEntity {
  final String id;
  final String name;
  final String email;
  final String role;

  const UserEntity({
    required this.id,
    required this.name,
    required this.email,
    required this.role,
  });
}
```

### `login_credential_entity.dart`

```dart
class LoginCredentialEntity {
  final String email;
  final String password;

  const LoginCredentialEntity({
    required this.email,
    required this.password,
  });
}
```

### `auth_token_entity.dart`

```dart
class AuthTokenEntity {
  final String accessToken;
  final String refreshToken;
  final DateTime expiredAt;

  const AuthTokenEntity({
    required this.accessToken,
    required this.refreshToken,
    required this.expiredAt,
  });
}
```

### `auth_status_entity.dart`

```dart
enum AuthStatusEntity {
  authenticated,
  unauthenticated,
  expired,
}
```

---

## 1.4 Use Case yang Diperlukan

Use case berisi tindakan atau proses bisnis yang dilakukan oleh aplikasi. Pada fitur Login dan Autentikasi, use case yang diperlukan adalah sebagai berikut:

| No | Use Case                 | Fungsi                                                                   |
| -- | ------------------------ | ------------------------------------------------------------------------ |
| 1  | `LoginUseCase`           | Memproses login berdasarkan email dan password                           |
| 2  | `LogoutUseCase`          | Menghapus sesi login dan token dari penyimpanan lokal                    |
| 3  | `CheckAuthStatusUseCase` | Mengecek apakah pengguna masih login atau token masih valid              |
| 4  | `GetCurrentUserUseCase`  | Mengambil data pengguna yang sedang login                                |
| 5  | `RefreshTokenUseCase`    | Memperbarui access token jika token lama sudah kedaluwarsa               |
| 6  | `SaveTokenUseCase`       | Menyimpan token autentikasi secara aman                                  |
| 7  | `RegisterUseCase`        | Memproses pendaftaran akun baru jika aplikasi menyediakan fitur register |

---

## 1.5 Repository Interface pada Domain Layer

Repository interface berfungsi sebagai kontrak antara Domain Layer dan Data Layer. Domain Layer hanya mengetahui kontrak ini, bukan detail teknis seperti API endpoint atau database lokal.

### `auth_repository.dart`

```dart
abstract class AuthRepository {
  Future<UserEntity> login(String email, String password);

  Future<void> logout();

  Future<bool> checkAuthStatus();

  Future<UserEntity?> getCurrentUser();

  Future<AuthTokenEntity> refreshToken();

  Future<void> saveToken(AuthTokenEntity token);
}
```

Dengan adanya repository interface, use case dapat memanggil repository tanpa mengetahui apakah data berasal dari API, database lokal, atau secure storage.

---

## 1.6 Contoh Use Case Login

### `login_usecase.dart`

```dart
class LoginUseCase {
  final AuthRepository repository;

  LoginUseCase(this.repository);

  Future<UserEntity> call({
    required String email,
    required String password,
  }) async {
    if (email.isEmpty || password.isEmpty) {
      throw Exception('Email dan password tidak boleh kosong');
    }

    return await repository.login(email, password);
  }
}
```

Use case di atas memiliki tanggung jawab untuk menerima input login, memvalidasi input dasar, lalu memanggil repository.

---

## 1.7 Data Source yang Digunakan

Data source berada pada Data Layer. Data source bertugas mengambil atau menyimpan data dari sumber tertentu.

| No | Data Source               | Fungsi                                                                          |
| -- | ------------------------- | ------------------------------------------------------------------------------- |
| 1  | `AuthRemoteDataSource`    | Mengirim request login, register, refresh token, dan mengambil user dari server |
| 2  | `AuthLocalDataSource`     | Menyimpan data user sederhana atau status login secara lokal                    |
| 3  | `SecureStorageDataSource` | Menyimpan token autentikasi secara aman                                         |
| 4  | `AuthRepositoryImpl`      | Menghubungkan repository interface dengan remote dan local data source          |

---

## 1.8 Contoh Data Source

### `auth_remote_data_source.dart`

```dart
abstract class AuthRemoteDataSource {
  Future<UserModel> login(String email, String password);
  Future<AuthTokenModel> refreshToken(String refreshToken);
}
```

### `auth_local_data_source.dart`

```dart
abstract class AuthLocalDataSource {
  Future<void> saveUser(UserModel user);
  Future<UserModel?> getCurrentUser();
  Future<void> clearUser();
}
```

### `secure_storage_data_source.dart`

```dart
abstract class SecureStorageDataSource {
  Future<void> saveAccessToken(String token);
  Future<String?> getAccessToken();
  Future<void> saveRefreshToken(String token);
  Future<String?> getRefreshToken();
  Future<void> clearToken();
}
```

---

## 1.9 Alur Login di Presentation Layer

Presentation Layer berisi halaman, widget, event, state, dan BLoC/ViewModel. Pada fitur login, alurnya adalah sebagai berikut:

1. Pengguna membuka halaman login.
2. Pengguna mengisi email dan password.
3. Pengguna menekan tombol login.
4. `LoginPage` mengirim event `LoginSubmitted` ke `AuthBloc`.
5. `AuthBloc` mengubah state menjadi `AuthLoading`.
6. `AuthBloc` memanggil `LoginUseCase`.
7. `LoginUseCase` memanggil `AuthRepository`.
8. `AuthRepositoryImpl` memanggil `AuthRemoteDataSource`.
9. Server memvalidasi akun dan mengembalikan data user serta token.
10. Token disimpan melalui `SecureStorageDataSource`.
11. Data user dapat disimpan melalui `AuthLocalDataSource`.
12. Jika berhasil, `AuthBloc` mengubah state menjadi `AuthSuccess`.
13. UI berpindah ke halaman utama.
14. Jika gagal, `AuthBloc` mengubah state menjadi `AuthFailure`.

---

## 1.10 Diagram Alur Login

```mermaid
flowchart TD
    A[User membuka Login Page] --> B[User mengisi email dan password]
    B --> C[Klik tombol Login]
    C --> D[LoginPage mengirim LoginSubmitted]
    D --> E[AuthBloc menerima event]
    E --> F[State berubah menjadi AuthLoading]
    F --> G[AuthBloc memanggil LoginUseCase]
    G --> H[LoginUseCase memanggil AuthRepository]
    H --> I[AuthRepositoryImpl memanggil AuthRemoteDataSource]
    I --> J[Server memvalidasi login]
    J --> K{Login berhasil?}
    K -->|Ya| L[Simpan token ke Secure Storage]
    L --> M[Simpan data user lokal]
    M --> N[State berubah menjadi AuthSuccess]
    N --> O[Navigasi ke Home Page]
    K -->|Tidak| P[State berubah menjadi AuthFailure]
    P --> Q[Tampilkan pesan error]
```

---

## 1.11 Event dan State untuk AuthBloc

### `auth_event.dart`

```dart
abstract class AuthEvent {}

class LoginSubmitted extends AuthEvent {
  final String email;
  final String password;

  LoginSubmitted({
    required this.email,
    required this.password,
  });
}

class LogoutRequested extends AuthEvent {}

class CheckAuthStatusRequested extends AuthEvent {}
```

### `auth_state.dart`

```dart
abstract class AuthState {}

class AuthInitial extends AuthState {}

class AuthLoading extends AuthState {}

class AuthSuccess extends AuthState {
  final UserEntity user;

  AuthSuccess(this.user);
}

class AuthFailure extends AuthState {
  final String message;

  AuthFailure(this.message);
}

class AuthUnauthenticated extends AuthState {}
```

---

# 2. Dekomposisi Pekerjaan Tim dalam Proyek MVVM dengan 4 Developer

## 2.1 Gambaran Umum MVVM

MVVM adalah singkatan dari **Model-View-ViewModel**. Dalam Flutter, MVVM cocok digunakan karena sejalan dengan konsep reactive UI. View hanya bertugas menampilkan data, ViewModel mengelola state dan logika presentasi, sedangkan Model mengatur struktur data serta komunikasi dengan repository atau service.

Pembagian tanggung jawab dalam MVVM dapat membantu tim bekerja lebih rapi karena setiap developer memiliki area kerja yang jelas.

---

## 2.2 Pembagian Tugas 4 Developer

| Developer   | Bagian    | Tanggung Jawab Utama                                                        |
| ----------- | --------- | --------------------------------------------------------------------------- |
| Developer 1 | Model     | Membuat model, entity, repository, service, dan API integration             |
| Developer 2 | ViewModel | Mengelola state, validasi input, loading, error, dan pemanggilan repository |
| Developer 3 | View      | Membuat tampilan UI, halaman, widget, layout, dan navigasi                  |
| Developer 4 | Testing   | Membuat unit test, widget test, integration test, dan laporan bug           |

---

## 2.3 Developer 1: Model

Developer 1 bertanggung jawab pada bagian data dan logika dasar aplikasi.

### Tugas Developer 1

1. Membuat class model seperti `UserModel`, `ProductModel`, dan `OrderModel`.
2. Membuat entity jika aplikasi membutuhkan pemisahan antara domain dan data.
3. Membuat fungsi `fromJson()` dan `toJson()`.
4. Membuat repository interface dan repository implementation.
5. Membuat service untuk mengambil data dari API.
6. Menentukan struktur response yang akan dikirim ke ViewModel.
7. Mengatur komunikasi dengan database lokal jika diperlukan.

### Batas Tanggung Jawab Developer 1

Developer Model tidak boleh mengatur tampilan UI. Developer ini juga tidak boleh mengatur state visual seperti loading, success, dan error pada layar. Tugasnya hanya menyediakan data yang bersih dan siap digunakan oleh ViewModel.

---

## 2.4 Developer 2: ViewModel

Developer 2 bertanggung jawab pada bagian state dan logika presentasi.

### Tugas Developer 2

1. Membuat class seperti `LoginViewModel`, `ProductViewModel`, atau `ProfileViewModel`.
2. Mengatur state seperti `idle`, `loading`, `success`, dan `error`.
3. Memanggil repository untuk mengambil atau mengirim data.
4. Melakukan validasi input dari pengguna.
5. Menyediakan data yang siap ditampilkan oleh View.
6. Memberikan notifikasi ke View menggunakan `ChangeNotifier`, Provider, Riverpod, atau state management lain.
7. Menyimpan pesan error yang akan ditampilkan pada UI.

### Batas Tanggung Jawab Developer 2

Developer ViewModel tidak membuat desain UI secara langsung. ViewModel juga tidak boleh memanggil widget, tidak boleh menggunakan `BuildContext` secara berlebihan, dan tidak boleh mengatur tampilan visual. ViewModel hanya menyediakan state dan data untuk View.

---

## 2.5 Developer 3: View

Developer 3 bertanggung jawab pada tampilan aplikasi.

### Tugas Developer 3

1. Membuat halaman seperti `LoginPage`, `ProductListPage`, dan `ProductDetailPage`.
2. Membuat widget reusable seperti button, text field, card, dialog, dan list item.
3. Menghubungkan View dengan ViewModel.
4. Menampilkan loading indicator ketika state sedang loading.
5. Menampilkan pesan error ketika state error.
6. Menampilkan data ketika state success.
7. Mengatur layout agar responsif dan nyaman digunakan.

### Batas Tanggung Jawab Developer 3

Developer View tidak boleh menulis logika bisnis di dalam widget. View juga tidak boleh langsung memanggil API atau repository. View hanya menerima data dari ViewModel dan meneruskan aksi pengguna ke ViewModel.

---

## 2.6 Developer 4: Testing

Developer 4 bertanggung jawab memastikan fitur berjalan sesuai kebutuhan.

### Tugas Developer 4

1. Membuat unit test untuk ViewModel.
2. Membuat unit test untuk repository.
3. Membuat widget test untuk halaman utama.
4. Membuat integration test untuk alur fitur penting.
5. Menguji kondisi berhasil, gagal, loading, dan empty state.
6. Membuat laporan bug jika ditemukan masalah.
7. Memastikan perubahan kode tidak merusak fitur yang sudah ada.

### Batas Tanggung Jawab Developer 4

Developer Testing tidak boleh mengubah fitur utama tanpa koordinasi. Jika ditemukan bug, developer testing harus mencatat bug tersebut, menjelaskan langkah reproduksi, lalu mengomunikasikannya kepada developer yang bertanggung jawab.

---

## 2.7 Aturan Agar Tidak Terjadi Konflik

Agar pekerjaan tim dalam proyek MVVM tidak saling bertabrakan, diperlukan beberapa aturan berikut:

1. Setiap developer bekerja pada folder sesuai tanggung jawabnya.
2. Developer Model fokus pada folder `models`, `repositories`, dan `services`.
3. Developer ViewModel fokus pada folder `viewmodels`.
4. Developer View fokus pada folder `views` dan `widgets`.
5. Developer Testing fokus pada folder `test`.
6. Setiap perubahan pada struktur model harus dikomunikasikan kepada ViewModel developer.
7. Setiap perubahan pada output ViewModel harus dikomunikasikan kepada View developer.
8. Gunakan branch Git berbeda untuk setiap fitur.
9. Gunakan pull request sebelum melakukan merge ke branch utama.
10. Lakukan code review minimal oleh satu anggota tim.
11. Jangan menulis logika bisnis di View.
12. Jangan memanggil API langsung dari View.
13. Jangan mengubah kontrak repository tanpa diskusi tim.
14. Dokumentasikan perubahan penting di README atau catatan proyek.

---

## 2.8 Contoh Pembagian Folder MVVM

```txt
lib/
├── models/
│   └── product_model.dart
├── repositories/
│   └── product_repository.dart
├── services/
│   └── product_api_service.dart
├── viewmodels/
│   └── product_viewmodel.dart
├── views/
│   └── product_list_view.dart
├── widgets/
│   └── product_card.dart
└── main.dart

test/
├── viewmodels/
│   └── product_viewmodel_test.dart
├── repositories/
│   └── product_repository_test.dart
└── widgets/
    └── product_list_view_test.dart
```

---

## 2.9 Diagram Pembagian Kerja MVVM

```mermaid
flowchart LR
    A[Developer 1: Model] --> B[Repository dan Service]
    B --> C[Developer 2: ViewModel]
    C --> D[Developer 3: View]
    D --> E[User Interface]

    F[Developer 4: Testing] --> A
    F --> C
    F --> D
```

---

# 3. Daftar File Fitur Daftar Produk dengan Clean Architecture + BLoC

## 3.1 Gambaran Umum Fitur

Fitur **Daftar Produk** bertujuan untuk menampilkan list produk kepada pengguna. Data produk dapat berasal dari API atau cache lokal. Dengan Clean Architecture + BLoC, fitur ini dipisahkan menjadi tiga layer utama:

1. **Domain Layer**
   Berisi entity, repository interface, dan use case.

2. **Data Layer**
   Berisi model, data source, dan repository implementation.

3. **Presentation Layer**
   Berisi page, widget, event, state, dan BLoC.

---

## 3.2 Struktur Folder Clean Architecture + BLoC

```txt
lib/
├── core/
│   ├── error/
│   │   └── failure.dart
│   ├── network/
│   │   └── api_client.dart
│   └── usecase/
│       └── usecase.dart
│
├── features/
│   └── product/
│       ├── data/
│       │   ├── datasources/
│       │   │   ├── product_remote_data_source.dart
│       │   │   └── product_local_data_source.dart
│       │   ├── models/
│       │   │   └── product_model.dart
│       │   └── repositories/
│       │       └── product_repository_impl.dart
│       │
│       ├── domain/
│       │   ├── entities/
│       │   │   └── product_entity.dart
│       │   ├── repositories/
│       │   │   └── product_repository.dart
│       │   └── usecases/
│       │       ├── get_product_list.dart
│       │       └── get_product_detail.dart
│       │
│       └── presentation/
│           ├── bloc/
│           │   ├── product_bloc.dart
│           │   ├── product_event.dart
│           │   └── product_state.dart
│           ├── pages/
│           │   └── product_list_page.dart
│           └── widgets/
│               ├── product_card.dart
│               ├── product_loading_widget.dart
│               ├── product_error_widget.dart
│               └── product_empty_widget.dart
│
└── injection_container.dart
```

---

## 3.3 Daftar File dan Tanggung Jawab

| No | Nama File                         | Lokasi                                       | Tanggung Jawab                                                                  |
| -- | --------------------------------- | -------------------------------------------- | ------------------------------------------------------------------------------- |
| 1  | `failure.dart`                    | `lib/core/error/`                            | Mendefinisikan class error atau failure yang digunakan secara global            |
| 2  | `api_client.dart`                 | `lib/core/network/`                          | Mengatur konfigurasi HTTP client untuk request API                              |
| 3  | `usecase.dart`                    | `lib/core/usecase/`                          | Menyediakan kontrak dasar untuk semua use case                                  |
| 4  | `product_entity.dart`             | `lib/features/product/domain/entities/`      | Merepresentasikan data produk murni di Domain Layer                             |
| 5  | `product_repository.dart`         | `lib/features/product/domain/repositories/`  | Mendefinisikan kontrak repository produk                                        |
| 6  | `get_product_list.dart`           | `lib/features/product/domain/usecases/`      | Use case untuk mengambil daftar produk                                          |
| 7  | `get_product_detail.dart`         | `lib/features/product/domain/usecases/`      | Use case untuk mengambil detail produk berdasarkan id                           |
| 8  | `product_model.dart`              | `lib/features/product/data/models/`          | Model data produk, termasuk `fromJson()` dan `toJson()`                         |
| 9  | `product_remote_data_source.dart` | `lib/features/product/data/datasources/`     | Mengambil data produk dari API atau server                                      |
| 10 | `product_local_data_source.dart`  | `lib/features/product/data/datasources/`     | Menyimpan dan mengambil cache produk dari database lokal                        |
| 11 | `product_repository_impl.dart`    | `lib/features/product/data/repositories/`    | Implementasi konkret dari `ProductRepository`                                   |
| 12 | `product_event.dart`              | `lib/features/product/presentation/bloc/`    | Mendefinisikan event seperti `LoadProducts` dan `RefreshProducts`               |
| 13 | `product_state.dart`              | `lib/features/product/presentation/bloc/`    | Mendefinisikan state seperti loading, loaded, error, dan empty                  |
| 14 | `product_bloc.dart`               | `lib/features/product/presentation/bloc/`    | Mengelola event, memanggil use case, dan menghasilkan state                     |
| 15 | `product_list_page.dart`          | `lib/features/product/presentation/pages/`   | Halaman utama untuk menampilkan daftar produk                                   |
| 16 | `product_card.dart`               | `lib/features/product/presentation/widgets/` | Widget untuk menampilkan satu item produk                                       |
| 17 | `product_loading_widget.dart`     | `lib/features/product/presentation/widgets/` | Widget loading ketika data sedang dimuat                                        |
| 18 | `product_error_widget.dart`       | `lib/features/product/presentation/widgets/` | Widget untuk menampilkan pesan error                                            |
| 19 | `product_empty_widget.dart`       | `lib/features/product/presentation/widgets/` | Widget ketika daftar produk kosong                                              |
| 20 | `injection_container.dart`        | `lib/`                                       | Mengatur dependency injection untuk data source, repository, use case, dan BLoC |

---

## 3.4 Contoh File Domain Layer

### `product_entity.dart`

```dart
class ProductEntity {
  final String id;
  final String name;
  final double price;
  final String imageUrl;
  final String description;

  const ProductEntity({
    required this.id,
    required this.name,
    required this.price,
    required this.imageUrl,
    required this.description,
  });
}
```

### `product_repository.dart`

```dart
abstract class ProductRepository {
  Future<List<ProductEntity>> getProductList();

  Future<ProductEntity> getProductDetail(String id);
}
```

### `get_product_list.dart`

```dart
class GetProductList {
  final ProductRepository repository;

  GetProductList(this.repository);

  Future<List<ProductEntity>> call() async {
    return await repository.getProductList();
  }
}
```

### `get_product_detail.dart`

```dart
class GetProductDetail {
  final ProductRepository repository;

  GetProductDetail(this.repository);

  Future<ProductEntity> call(String id) async {
    return await repository.getProductDetail(id);
  }
}
```

---

## 3.5 Contoh File Data Layer

### `product_model.dart`

```dart
class ProductModel extends ProductEntity {
  const ProductModel({
    required super.id,
    required super.name,
    required super.price,
    required super.imageUrl,
    required super.description,
  });

  factory ProductModel.fromJson(Map<String, dynamic> json) {
    return ProductModel(
      id: json['id'].toString(),
      name: json['name'] ?? '',
      price: (json['price'] as num).toDouble(),
      imageUrl: json['image_url'] ?? '',
      description: json['description'] ?? '',
    );
  }

  Map<String, dynamic> toJson() {
    return {
      'id': id,
      'name': name,
      'price': price,
      'image_url': imageUrl,
      'description': description,
    };
  }
}
```

### `product_remote_data_source.dart`

```dart
abstract class ProductRemoteDataSource {
  Future<List<ProductModel>> getProductList();

  Future<ProductModel> getProductDetail(String id);
}

class ProductRemoteDataSourceImpl implements ProductRemoteDataSource {
  final ApiClient apiClient;

  ProductRemoteDataSourceImpl({required this.apiClient});

  @override
  Future<List<ProductModel>> getProductList() async {
    final response = await apiClient.get('/products');

    return (response as List)
        .map((json) => ProductModel.fromJson(json))
        .toList();
  }

  @override
  Future<ProductModel> getProductDetail(String id) async {
    final response = await apiClient.get('/products/$id');

    return ProductModel.fromJson(response);
  }
}
```

### `product_local_data_source.dart`

```dart
abstract class ProductLocalDataSource {
  Future<void> cacheProducts(List<ProductModel> products);

  Future<List<ProductModel>> getCachedProducts();
}
```

### `product_repository_impl.dart`

```dart
class ProductRepositoryImpl implements ProductRepository {
  final ProductRemoteDataSource remoteDataSource;
  final ProductLocalDataSource localDataSource;

  ProductRepositoryImpl({
    required this.remoteDataSource,
    required this.localDataSource,
  });

  @override
  Future<List<ProductEntity>> getProductList() async {
    try {
      final remoteProducts = await remoteDataSource.getProductList();
      await localDataSource.cacheProducts(remoteProducts);
      return remoteProducts;
    } catch (e) {
      return await localDataSource.getCachedProducts();
    }
  }

  @override
  Future<ProductEntity> getProductDetail(String id) async {
    return await remoteDataSource.getProductDetail(id);
  }
}
```

---

## 3.6 Contoh File Presentation Layer dengan BLoC

### `product_event.dart`

```dart
abstract class ProductEvent {}

class LoadProducts extends ProductEvent {}

class RefreshProducts extends ProductEvent {}

class LoadProductDetail extends ProductEvent {
  final String productId;

  LoadProductDetail(this.productId);
}
```

### `product_state.dart`

```dart
abstract class ProductState {}

class ProductInitial extends ProductState {}

class ProductLoading extends ProductState {}

class ProductLoaded extends ProductState {
  final List<ProductEntity> products;

  ProductLoaded(this.products);
}

class ProductEmpty extends ProductState {}

class ProductError extends ProductState {
  final String message;

  ProductError(this.message);
}
```

### `product_bloc.dart`

```dart
class ProductBloc extends Bloc<ProductEvent, ProductState> {
  final GetProductList getProductList;

  ProductBloc({
    required this.getProductList,
  }) : super(ProductInitial()) {
    on<LoadProducts>(_onLoadProducts);
    on<RefreshProducts>(_onRefreshProducts);
  }

  Future<void> _onLoadProducts(
    LoadProducts event,
    Emitter<ProductState> emit,
  ) async {
    emit(ProductLoading());

    try {
      final products = await getProductList();

      if (products.isEmpty) {
        emit(ProductEmpty());
      } else {
        emit(ProductLoaded(products));
      }
    } catch (e) {
      emit(ProductError('Gagal memuat daftar produk'));
    }
  }

  Future<void> _onRefreshProducts(
    RefreshProducts event,
    Emitter<ProductState> emit,
  ) async {
    add(LoadProducts());
  }
}
```

---

## 3.7 Contoh Page dan Widget

### `product_list_page.dart`

```dart
class ProductListPage extends StatelessWidget {
  const ProductListPage({super.key});

  @override
  Widget build(BuildContext context) {
    return BlocProvider(
      create: (_) => sl<ProductBloc>()..add(LoadProducts()),
      child: Scaffold(
        appBar: AppBar(
          title: const Text('Daftar Produk'),
        ),
        body: BlocBuilder<ProductBloc, ProductState>(
          builder: (context, state) {
            if (state is ProductLoading) {
              return const ProductLoadingWidget();
            }

            if (state is ProductError) {
              return ProductErrorWidget(message: state.message);
            }

            if (state is ProductEmpty) {
              return const ProductEmptyWidget();
            }

            if (state is ProductLoaded) {
              return ListView.builder(
                itemCount: state.products.length,
                itemBuilder: (context, index) {
                  return ProductCard(product: state.products[index]);
                },
              );
            }

            return const SizedBox();
          },
        ),
      ),
    );
  }
}
```

### `product_card.dart`

```dart
class ProductCard extends StatelessWidget {
  final ProductEntity product;

  const ProductCard({
    super.key,
    required this.product,
  });

  @override
  Widget build(BuildContext context) {
    return Card(
      margin: const EdgeInsets.all(8),
      child: ListTile(
        leading: Image.network(
          product.imageUrl,
          width: 50,
          height: 50,
          fit: BoxFit.cover,
        ),
        title: Text(product.name),
        subtitle: Text(product.description),
        trailing: Text('Rp ${product.price}'),
      ),
    );
  }
}
```

### `product_loading_widget.dart`

```dart
class ProductLoadingWidget extends StatelessWidget {
  const ProductLoadingWidget({super.key});

  @override
  Widget build(BuildContext context) {
    return const Center(
      child: CircularProgressIndicator(),
    );
  }
}
```

### `product_error_widget.dart`

```dart
class ProductErrorWidget extends StatelessWidget {
  final String message;

  const ProductErrorWidget({
    super.key,
    required this.message,
  });

  @override
  Widget build(BuildContext context) {
    return Center(
      child: Text(message),
    );
  }
}
```

### `product_empty_widget.dart`

```dart
class ProductEmptyWidget extends StatelessWidget {
  const ProductEmptyWidget({super.key});

  @override
  Widget build(BuildContext context) {
    return const Center(
      child: Text('Produk belum tersedia'),
    );
  }
}
```

---

## 3.8 Dependency Injection

### `injection_container.dart`

```dart
final sl = GetIt.instance;

Future<void> initDependencies() async {
  // Core
  sl.registerLazySingleton<ApiClient>(() => ApiClient());

  // Data Sources
  sl.registerLazySingleton<ProductRemoteDataSource>(
    () => ProductRemoteDataSourceImpl(apiClient: sl()),
  );

  sl.registerLazySingleton<ProductLocalDataSource>(
    () => ProductLocalDataSourceImpl(),
  );

  // Repository
  sl.registerLazySingleton<ProductRepository>(
    () => ProductRepositoryImpl(
      remoteDataSource: sl(),
      localDataSource: sl(),
    ),
  );

  // Use Cases
  sl.registerLazySingleton(() => GetProductList(sl()));
  sl.registerLazySingleton(() => GetProductDetail(sl()));

  // BLoC
  sl.registerFactory(
    () => ProductBloc(
      getProductList: sl(),
    ),
  );
}
```

---

## 3.9 Alur Kerja Fitur Daftar Produk

Alur kerja fitur daftar produk adalah sebagai berikut:

1. Pengguna membuka halaman `ProductListPage`.
2. `ProductListPage` membuat `ProductBloc`.
3. `ProductListPage` mengirim event `LoadProducts`.
4. `ProductBloc` menerima event dan mengubah state menjadi `ProductLoading`.
5. `ProductBloc` memanggil use case `GetProductList`.
6. `GetProductList` memanggil `ProductRepository`.
7. `ProductRepositoryImpl` mengambil data dari `ProductRemoteDataSource`.
8. Jika data dari API berhasil diambil, data disimpan ke local cache.
9. Jika API gagal, repository mengambil data dari `ProductLocalDataSource`.
10. Data dikembalikan ke use case.
11. Use case mengembalikan data ke BLoC.
12. Jika data tersedia, BLoC mengubah state menjadi `ProductLoaded`.
13. Jika data kosong, BLoC mengubah state menjadi `ProductEmpty`.
14. Jika terjadi error, BLoC mengubah state menjadi `ProductError`.
15. UI menampilkan tampilan sesuai state yang diterima.

---

## 3.10 Diagram Alur Daftar Produk

```mermaid
flowchart TD
    A[User membuka ProductListPage] --> B[ProductListPage membuat ProductBloc]
    B --> C[Event LoadProducts dikirim]
    C --> D[ProductBloc menerima event]
    D --> E[State menjadi ProductLoading]
    E --> F[ProductBloc memanggil GetProductList]
    F --> G[GetProductList memanggil ProductRepository]
    G --> H[ProductRepositoryImpl memanggil RemoteDataSource]
    H --> I{API berhasil?}
    I -->|Ya| J[Data produk diterima dari server]
    J --> K[Data disimpan ke local cache]
    K --> L[State menjadi ProductLoaded]
    I -->|Tidak| M[Ambil data dari LocalDataSource]
    M --> N{Cache tersedia?}
    N -->|Ya| L
    N -->|Tidak| O[State menjadi ProductError]
    L --> P[UI menampilkan daftar produk]
    O --> Q[UI menampilkan pesan error]
```

---

## 3.11 Alasan Menggunakan Clean Architecture + BLoC untuk Daftar Produk

Clean Architecture + BLoC cocok digunakan untuk fitur daftar produk karena:

1. Struktur kode lebih rapi dan mudah dipahami.
2. Setiap file memiliki tanggung jawab yang jelas.
3. Logika bisnis tidak bercampur dengan UI.
4. Data source dapat diganti tanpa mengubah domain layer.
5. BLoC membantu mengelola state secara terstruktur.
6. Fitur lebih mudah diuji menggunakan unit test.
7. Cocok untuk proyek skala menengah hingga besar.
8. Memudahkan kerja tim karena pembagian folder dan tanggung jawab lebih jelas.

---

## Kesimpulan

Berdasarkan dekomposisi di atas, dapat disimpulkan bahwa arsitektur sangat berpengaruh terhadap kualitas kode Flutter. Pada fitur Login dan Autentikasi, Clean Architecture membantu memisahkan entity, use case, repository, data source, dan presentation layer secara jelas. Pemisahan ini membuat fitur lebih aman, mudah diuji, dan mudah dikembangkan.

Pada proyek MVVM dengan 4 developer, pembagian tugas harus dibuat tegas. Developer Model fokus pada data dan repository, Developer ViewModel fokus pada state dan logika presentasi, Developer View fokus pada tampilan, sedangkan Developer Testing fokus pada pengujian. Pembagian ini membantu menghindari konflik kerja dan mempercepat proses pengembangan.

Pada fitur Daftar Produk, Clean Architecture + BLoC memberikan struktur yang sistematis melalui pemisahan domain, data, dan presentation. Dengan pendekatan ini, aplikasi Flutter menjadi lebih mudah dipelihara, lebih siap dikembangkan, dan lebih sesuai untuk proyek yang dikerjakan secara tim.

Prinsip utama yang dapat diambil adalah bahwa arsitektur terbaik bukan selalu yang paling kompleks, tetapi yang paling sesuai dengan kebutuhan proyek. Untuk proyek kecil, MVVM sederhana mungkin sudah cukup. Namun, untuk proyek besar, tim banyak, dan fitur kompleks, Clean Architecture + BLoC menjadi pilihan yang lebih tepat.
