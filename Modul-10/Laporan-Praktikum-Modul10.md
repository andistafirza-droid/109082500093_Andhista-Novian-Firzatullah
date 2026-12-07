# <h1 align="center">Laporan Praktikum Modul 10 - TREE (Bagian Pertama)</h1>
<p align="center">Andhista Novian Firzatullah - 109082500092</p>

## Dasar Teori
Struktur data *tree* (pohon) adalah struktur data non-linear yang digunakan untuk menyimpan serta mengorganisasikan sekumpulan *node* secara hierarkis, berbeda dengan struktur data linear seperti *array*, *stack*, maupun *queue* [1]. Pada struktur ini, terdapat satu simpul paling atas tanpa pendahulu yang disebut sebagai *root* (akar), sementara simpul lainnya memiliki satu induk (*parent*) dan dapat memiliki satu atau lebih anak (*child*) tanpa membentuk siklus atau *loop* [1]. Komponen utama lainnya dalam *tree* mencakup *sibling* (simpul dengan *parent* yang sama), *leaf node* (simpul daun yang tidak memiliki anak), *subtree* (bagian cabang yang membentuk pohon tersendiri), serta *height* yang menunjukkan kedalaman maksimum suatu pohon [1].

Dalam penerapannya, *tree* terbagi ke dalam beberapa jenis sesuai aturan strukturnya, seperti *General Tree*, *Binary Tree* (setiap *node* maksimal memiliki dua anak yaitu *left child* dan *right child*), *Complete Binary Tree*, *Binary Search Tree* (BST), hingga *AVL Tree* dan *B-Tree* [1]. Pada *Binary Search Tree*, penempatan data diatur secara terurut di mana nilai *left child* selalu lebih kecil daripada *parent*-nya, sedangkan nilai *right child* selalu lebih besar daripada *parent*-nya sehingga mempercepat proses pencarian data dibandingkan pencarian linear [1]. Untuk mengunjungi seluruh *node* di dalam *tree*, digunakan metode penelusuran (*traversal*) yang meliputi *Pre-order* (*Root* $\rightarrow$ *Left* $\rightarrow$ *Right*), *In-order* (*Left* $\rightarrow$ *Root* $\rightarrow$ *Right*), dan *Post-order* (*Left* $\rightarrow$ *Right* $\rightarrow$ *Root*) [1].

### A. Fungsi Rekursif<br/>
Fungsi rekursif merupakan subprogram yang memanggil dirinya sendiri secara berulang selama kondisi pemanggilan terpenuhi hingga mencapai kondisi khusus (*special condition*) yang menghentikan proses rekursi. Pendekatan rekursif sangat efektif digunakan untuk menyelesaikan permasalahan yang memiliki pola berulang secara teratur, termasuk dalam operasi penyisipan, pencarian, maupun penelusuran (*traversal*) pada struktur data *tree*.

### B. Jenis dan Operasi pada Binary Search Tree<br/>
*Binary Search Tree* (BST) memfasilitasi berbagai operasi dasar untuk mengelola data hierarkis secara terstruktur
#### 1. Operasi Insert dan Search
Penambahan data (*insert*) dilakukan dengan membandingkan nilai baru terhadap *node* saat ini untuk ditempatkan di subpohon kiri jika lebih kecil atau subpohon kanan jika lebih besar, sedangkan pencarian (*search*) menelusuri cabang kiri atau kanan secara bertahap hingga nilai ditemukan atau mencapai *NULL* [1].
#### 2. Operasi Delete, Most-Left, dan Most-Right
Penghapusan simpul (*delete*) menyesuaikan kondisi jumlah anak pada *node* target (baik berupa *leaf*, memiliki satu anak, maupun dua anak), sementara pencarian nilai ekstrem memanfaatkan penelusuran *most-left* untuk menemukan nilai terkecil dan *most-right* untuk menemukan nilai terbesar [1].
#### 3. Traversal Binary Tree
Proses kunjungan seluruh elemen pada *binary tree* dilakukan melalui tiga metode utama, yakni *Pre-order* untuk mencetak akar terlebih dahulu, *In-order* untuk menghasilkan urutan data yang terurut dari kecil ke besar pada BST, serta *Post-order* untuk memproses subpohon terlebih dahulu sebelum simpul akar [1].

## Guided #1

### 1. rekursif.h

```C++
#ifndef REKURSIF_H
#define REKURSIF_H

// Deklarasi fungsi rekursif pangkat 2.
int pangkat_2(int x);

#endif
```
File rekursif.h berperan sebagai header yang menyediakan deklarasi
fungsi pangkat_2. Include guard memastikan isi header tidak diproses
berulang ketika file tersebut disertakan lebih dari satu kali. Parameter
x bertipe integer dan digunakan sebagai eksponen pada perhitungan
bilangan 2.

### 2. rekursif.cpp

```C++
#include "rekursif.h"

//Implementasi fungsi rekursif pangkat 2.
int pangkat_2(int x) {
    // Kondisi khusus (base case)
    if (x == 0) {
        return 1;
    }
    // Pemanggilan fungsi itu sendiri (recursive case)
    else {
        return 2 * pangkat_2(x - 1);
    }
}
```
Pada rekursif.cpp, fungsi pangkat_2 memiliki kondisi berhenti ketika x
bernilai 0 dan mengembalikan 1. Jika kondisi tersebut belum terpenuhi,
fungsi mengalikan angka 2 dengan hasil pemanggilan pangkat_2 menggunakan
nilai x yang dikurangi satu. Dengan cara ini, perhitungan dilakukan
bertahap sampai mencapai base case.

### 3. main.cpp

```C++
#include <iostream>
#include "rekursif.h"

using namespace std;

int main() {
  int x;

  cout << "Menghitung pangkat 2 secara rekursif" << endl;
  cout << "Masukkan nilai x: ";
  cin >> x;

  if (x < 0) {
    cout << "Nilai x harus lebih besar atau sama dengan 0." << endl;
  } else {
    cout << "2" << x << " = " << pangkat_2(x) << endl;
  }

  return 0;
}
```
Program utama meminta pengguna memasukkan nilai x, kemudian memeriksa
apakah nilai tersebut negatif. Jika input memenuhi ketentuan, fungsi
pangkat_2 dipanggil dan hasilnya ditampilkan. Pemeriksaan ini mencegah
program menjalankan perhitungan dengan eksponen negatif yang tidak
ditangani oleh implementasi fungsi tersebut.

## Guided #2

### 1. bst.h

```C++
#ifndef BST_H
#define BST_H
#define Nil NULL

#include <iostream>
using namespace std;

typedef struct BST *node;

struct BST
{
  int angka;
  node left, right;
};

typedef node BinTree;

bool IsEmpty(BinTree tree);
void createTree(BinTree &tree);
node alokasi(int angka);
void dealokasi(node nodeHapus);

void insertNode(BinTree &tree, node nodeBaru);
void searchByData(BinTree tree, int angka);
void preOrder(BinTree tree);
void inOrder(BinTree tree);
void postOrder(BinTree tree);

bool deleteNode(BinTree &tree, int angka);
node mostRight(BinTree tree);
node mostLeft(BinTree tree);
void deleteTree(BinTree &tree);
int size(BinTree tree);
int height(BinTree tree);
#endif
```
Header bst.h memuat rancangan node BST. Setiap node menyimpan nilai pada
atribut angka dan memiliki dua pointer yang mengarah ke anak kiri serta
anak kanan. File ini juga mencantumkan deklarasi fungsi yang akan
digunakan untuk membuat tree, mengelola memori, memasukkan dan mencari
data, melakukan traversal, menghapus node, menemukan nilai terkecil atau
terbesar, serta menghitung jumlah node dan tinggi tree.
### 2. bst.cpp

```C++
#include "bst.h"
#include <iostream>

using namespace std;
// NOTE : parameter tree disini maksudnya merujuk ke node; baik itu node root atau node lain dari tree

bool isEmpty(BinTree tree)
{
    if (tree == Nil)
    {
        return true;
    }
    else
    {
        return false;
    }
}

void createTree(BinTree &tree)
{
    tree = Nil;
}

node alokasi(int angkaInput)
{
    node nodeBaru = new BST;
    nodeBaru->angka = angkaInput;
    nodeBaru->left = Nil;
    nodeBaru->right = Nil;
    return nodeBaru;
}

void dealokasi(node nodeHapus)
{
    delete nodeHapus;
}

void insertNode(BinTree &tree, node nodeBaru)
{
    if (tree == Nil)
    {
        tree = nodeBaru;
        cout << "Node " << nodeBaru->angka << " berhasil ditambahkan ke dalam tree!" << endl;
        return;
    }
    else if (nodeBaru->angka < tree->angka)
    {
        insertNode(tree->left, nodeBaru);
    }
    else if (nodeBaru->angka > tree->angka)
    {
        insertNode(tree->right, nodeBaru);
    }
}

void searchByData(BinTree tree, int angkaCari)
{
    if (isEmpty(tree) == true)
    {
        cout << "Tree kosong!" << endl;
    }
    else
    {
        node nodeBantu = tree;
        node parent = Nil;
        bool ketemu = false;
        while (nodeBantu != Nil)
        {
            if (angkaCari < nodeBantu->angka)
            {
                parent = nodeBantu;
                nodeBantu = nodeBantu->left;
            }
            else if (angkaCari > nodeBantu->angka)
            {
                parent = nodeBantu;
                nodeBantu = nodeBantu->right;
            }
            else if (angkaCari == nodeBantu->angka)
            {
                ketemu = true;
                break;
            }
        }
        if (ketemu == false)
        {
            cout << "Data tidak ditemukan" << endl;
        }
        else if (ketemu == true)
        {
            cout << "Data ditemukan didalam tree!" << endl;
            cout << "Data Angka : " << nodeBantu->angka << endl;

            // menampilkan parentnya & pengecekan sibling
            node sibling = Nil;
            if (parent != Nil)
            {
                cout << "Parent : " << parent->angka << endl;
                if (parent->left == nodeBantu)
                {
                    sibling = parent->right;
                }
                else if (parent->right == nodeBantu)
                {
                    sibling = parent->left;
                }
            }
            else
            {
                cout << "Parent : - (node root)" << endl;
            }

            // menampilkan siblingnya
            if (sibling != Nil)
            {
                cout << "Sibling : " << sibling->angka << endl;
            }
            else
            {
                cout << "Sibling : - " << endl;
            }

            // menampilkan childnya
            if (nodeBantu->left != Nil)
            {
                cout << "Child kiri : " << nodeBantu->left->angka << endl;
            }
            else if (nodeBantu->left == Nil)
            {
                cout << "Child kiri : -" << endl;
            }
            if (nodeBantu->right != Nil)
            {
                cout << "Child kanan : " << nodeBantu->right->angka << endl;
            }
            else if (nodeBantu->right == Nil)
            {
                cout << "Child kanan : -" << endl;
            }
        }
    }
}

void preOrder(BinTree tree)
{ // tengah - kiri - kanan atau root - child kiri - child kanan
    if (tree == Nil)
    {
        return;
    }
    cout << tree->angka << " - ";
    preOrder(tree->left);
    preOrder(tree->right);
}

void inOrder(BinTree tree)
{ // kiri - tengah - kanan atau child kiri - root - child kanan
    if (tree == Nil)
    {
        return;
    }
    inOrder(tree->left);
    cout << tree->angka << " - ";
    inOrder(tree->right);
}

void postOrder(BinTree tree)
{ // kiri - kanan - tengah atau child kiri - child kanan - root
    if (tree == Nil)
    {
        return;
    }
    postOrder(tree->left);
    postOrder(tree->right);
    cout << tree->angka << " - ";
}

bool deleteNode(BinTree &tree, int angka)
{
    if (tree == Nil)
    {
        return false; // data tidak ditemukan di subtree ini
    }
    else
    {
        if (angka < tree->angka)
        {
            return deleteNode(tree->left, angka);
        }
        else if (angka > tree->angka)
        {
            return deleteNode(tree->right, angka);
        }
        else
        {
            // jika node yang mau dihapus ditemukan
            // Case 1 : node yang mau dihapus adalah leaf
            if (tree->left == Nil && tree->right == Nil)
            {
                node tmp = tree;
                tree = Nil;
                dealokasi(tmp);
            }
            // Case 2 : node yang mau dihapus hanya punya right child
            else if (tree->left == Nil)
            {
                node tmp = tree;
                tree = tree->right;
                dealokasi(tmp);
            }
            // Case 3 : node yang mau dihapus hanya punya left child
            else if (tree->right == Nil)
            {
                node tmp = tree;
                tree = tree->left;
                dealokasi(tmp);
            }
            // Case 4 : jika node yang mau dihapus punya dua child, maka ambil mostleft dari subtree kanan untuk menggantikan node yang mau dihapus
            else
            {
                // mostleft dari subtree kanan = node successor (node penerus)
                node successor = mostLeft(tree->right);
                // salin data successor ke node saat ini
                tree->angka = successor->angka;
                // hapus successor pada subtree kanan
                return deleteNode(tree->right, successor->angka);
            }
            return true; // berhasil dihapus
        }
    }
}

node mostRight(BinTree tree)
{
    while (tree->right != Nil)
    {
        tree = tree->right;
    }
    return tree;
}

node mostLeft(BinTree tree)
{
    while (tree->left != Nil)
    {
        tree = tree->left;
    }
    return tree;
}

void deleteTree(BinTree &tree)
{
    if (tree == Nil)
    {
        return;
    }
    else
    {
        deleteTree(tree->left);
        deleteTree(tree->right);
        dealokasi(tree);
        tree = Nil;
    }
}

int size(BinTree tree)
{ // mengembalikan jumlah semua node
    if (isEmpty(tree) == true)
    {
        return 0;
    }
    else
    {
        return 1 + size(tree->left) + size(tree->right);
    }
    cout << endl;
}

int height(BinTree tree)
{ // mengembalikan jumlah level tree
    if (isEmpty(tree) == true)
    {
        return -1; // tree kosong jika height = -1
    }
    else
    {
        int hl = height(tree->left);
        int hr = height(tree->right);
        int maxHeight;
        if (hl > hr)
        {
            maxHeight = hl;
        }
        else
        {
            maxHeight = hr;
        }
        return 1 + maxHeight;
    }
    cout << endl;
}
```
File bst.cpp berisi realisasi fungsi-fungsi yang telah dideklarasikan
pada bst.h. Proses penyisipan dilakukan dengan membandingkan nilai pada
setiap node, sedangkan pencarian memeriksa cabang yang sesuai dan
menampilkan posisi node beserta hubungan parent, sibling, dan child.
Tersedia pula tiga fungsi traversal. Pada penghapusan, program menangani
node tanpa anak, node dengan satu anak, dan node dengan dua anak; untuk
kondisi terakhir, nilai node terkecil dari subtree kanan digunakan
sebagai pengganti. Fungsi lainnya dipakai untuk menghapus seluruh tree,
mencari nilai paling kecil atau besar, serta menghitung ukuran dan
tinggi tree.
### 3. main.cpp

```C++
#include <iostream>
#include "bst.h"

using namespace std;

int main()
{
    BinTree tree;
    createTree(tree);

    int pilih, angka;

    do
    {
        cout << "========= MENU BST =========" << endl;
        cout << "1. Insert Node" << endl;
        cout << "2. Delete Node" << endl;
        cout << "3. Search Data" << endl;
        cout << "4. Tampilkan PreOrder" << endl;
        cout << "5. Tampilkan InOrder" << endl;
        cout << "6. Tampilkan PostOrder" << endl;
        cout << "7. Size Tree (jumlah node)" << endl;
        cout << "8. Height Tree (tinggi level)" << endl;
        cout << "9. Tampilkan mostright" << endl;
        cout << "10. Tampilkan mostleft" << endl;
        cout << "11. Delete Seluruh Tree" << endl;
        cout << "0. Keluar" << endl;
        cout << "pilihan anda : ";
        cin >> pilih;
        cout << endl;

        switch (pilih)
        {
        case 1:
            cout << "Masukkan angka: ";
            cin >> angka;
            insertNode(tree, alokasi(angka));
            cout << endl;
            break;

        case 2:
            if (tree == nullptr)
            {
                cout << "Tree kosong!" << endl;
            }
            else
            {
                cout << "Masukkan angka yang ingin dihapus: ";
                cin >> angka;
                if (deleteNode(tree, angka))
                {
                    cout << "Data " << angka << " berhasil dihapus!" << endl;
                }
                else
                {
                    cout << "Data " << angka << " tidak ditemukan!" << endl;
                }
            }
            cout << endl;
            break;

        case 3:
            if (tree == nullptr)
            {
                cout << "Tree kosong!" << endl;
            }
            else
            {
                cout << "Masukkan angka yang ingin dicari: ";
                cin >> angka;
                searchByData(tree, angka);
            }
            cout << endl;
            break;

        case 4:
            if (tree == nullptr)
            {
                cout << "Tree kosong!" << endl;
            }
            else
            {
                cout << "PreOrder : ";
                preOrder(tree);
                cout << endl;
            }
            cout << endl;
            break;

        case 5:
            if (tree == nullptr)
            {
                cout << "Tree kosong!" << endl;
            }
            else
            {
                cout << "InOrder : ";
                inOrder(tree);
                cout << endl;
            }
            cout << endl;
            break;

        case 6:
            if (tree == nullptr)
            {
                cout << "Tree kosong!" << endl;
            }
            else
            {
                cout << "PostOrder : ";
                postOrder(tree);
                cout << endl;
            }
            cout << endl;
            break;

        case 7:
            cout << "Size Tree = " << size(tree) << endl;
            cout << endl;
            break;

        case 8:
            cout << "Height Tree = " << height(tree) << endl;
            cout << endl;
            break;

        case 9:
            if (tree == nullptr)
            {
                cout << "Tree kosong!" << endl;
                cout << endl;
            }
            else
            {
                cout << "Mostright : " << mostRight(tree)->angka << endl;
                cout << endl;
            }
            break;

        case 10:
            if (tree == nullptr)
            {
                cout << "Tree kosong!" << endl;
                cout << endl;
            }
            else
            {
                cout << "Mostleft : " << mostLeft(tree)->angka << endl;
                cout << endl;
            }
            break;

        case 11:
            if (tree == nullptr)
            {
                cout << "Tree kosong!" << endl;
            }
            else
            {
                deleteTree(tree);
                cout << "Seluruh tree berhasil dihapus!" << endl;
            }
            cout << endl;
            break;

        case 0:
            cout << "Keluar dari program..." << endl;
            break;

        default:
            cout << "Pilihan tidak valid!" << endl;
            break;
        }

    } while (pilih != 0);

    return 0;
}
```
Program main.cpp menjadi tempat pengguna memilih operasi BST melalui
menu. Perulangan do-while menjaga menu tetap tampil sampai pengguna
memilih keluar, sedangkan switch-case menentukan fungsi yang dijalankan
berdasarkan pilihan. Menu tersebut mencakup penambahan dan penghapusan
data, pencarian, tiga jenis traversal, penghitungan ukuran dan tinggi,
pencarian nilai minimum maupun maksimum, serta penghapusan seluruh node.
Beberapa pilihan juga memeriksa apakah tree masih kosong sebelum operasi
dilakukan.
## Unguided 

### 1. Buatlah ADT Binary Search Tree menggunakan Linked list sebagai berikut di dalam file “bstree.h”. Buatlah implementasi ADT Binary Search Tree pada file “bstree.cpp” dan cobalah hasil implementasi ADT pada file “main.cpp”.

### bstree.h
```C++
#ifndef BSTREE_H_INCLUDED
#define BSTREE_H_INCLUDED

#include <iostream>
#define Nil NULL

using namespace std;

typedef int infotype;
typedef struct Node *address;

struct Node {
    infotype info;
    address left;
    address right;
};

address alokasi(infotype x);
void insertNode(address &root, infotype x);
address findNode(infotype x, address root);
void printInorder(address root);
void InOrder(address root);

#endif
```

### bstree.cpp
```C++
#include "bstree.h"

address alokasi(infotype x) {
    address P = new Node;
    if (P != Nil) {
        P->info = x;
        P->left = Nil;
        P->right = Nil;
    }
    return P;
}

void insertNode(address &root, infotype x) {
    if (root == Nil) {
        root = alokasi(x);
    } else {
        if (x < root->info) {
            insertNode(root->left, x);
        } else if (x > root->info) {
            insertNode(root->right, x);
        }
    }
}

address findNode(infotype x, address root) {
    if (root == Nil || root->info == x) {
        return root;
    } else if (x < root->info) {
        return findNode(x, root->left);
    } else {
        return findNode(x, root->right);
    }
}

void printInorder(address root) {
    if (root != Nil) {
        printInorder(root->left);
        cout << root->info << " - ";
        printInorder(root->right);
    }
}

void InOrder(address root) {
    printInorder(root);
}
```

### main.cpp
```C++
#include <iostream>
#include "bstree.h"

using namespace std;

int main() {
    cout << "Hello world!" << endl;
    address root = Nil;
    insertNode(root, 1);
    insertNode(root, 2);
    insertNode(root, 6);
    insertNode(root, 4);
    insertNode(root, 5);
    insertNode(root, 3);
    insertNode(root, 6);
    insertNode(root, 7);
    InOrder(root);
    return 0;
}
```

### Output Unguided 1 :
![Screenshot Output Unguided 1](https://github.com/andistafirza-droid/109082500093_Andhista-Novian-Firzatullah/blob/main/Modul-10/Hasil%20Output/Hasil-Output-1.png)

Program pada soal pertama membangun BST menggunakan linked list dengan
memisahkan deklarasi, implementasi fungsi, dan program pengujian ke
dalam bstree.h, bstree.cpp, serta main.cpp. Fungsi insertNode
menempatkan setiap nilai pada posisi yang sesuai berdasarkan
perbandingan dengan node yang dilewati. Nilai 6 yang dimasukkan untuk
kedua kalinya tidak membuat node baru karena fungsi hanya memproses
nilai yang lebih kecil atau lebih besar. Setelah seluruh data
dimasukkan, InOrder mengunjungi cabang kiri, node saat ini, lalu cabang
kanan. Hasilnya adalah 1 - 2 - 3 - 4 - 5 - 6 - 7 - yang menunjukkan data
tersaji secara menaik.
### 2. Buatlah fungsi untuk menghitung jumlah node dengan fungsi berikut: fungsi hitungJumlahNode( root:address ) : integer /* fungsi mengembalikan integer banyak node yang ada di dalam BST*/, fungsi hitungTotalInfo( root:address, start:integer ) : integer /* fungsi mengembalikan jumlah (total) info dari node-node yang ada di dalam BST*/, fungsi hitungKedalaman( root:address, start:integer ) : integer /* fungsi rekursif mengembalikan integer kedalaman maksimal dari binary tree */.

### bstree.h
```C++
#ifndef BSTREE_H_INCLUDED
#define BSTREE_H_INCLUDED

#include <iostream>
#define Nil NULL

using namespace std;

typedef int infotype;
typedef struct Node *address;

struct Node {
    infotype info;
    address left;
    address right;
};

address alokasi(infotype x);
void insertNode(address &root, infotype x);
address findNode(infotype x, address root);
void printInorder(address root);
void InOrder(address root);

int hitungJumlahNode(address root);
int hitungNode(address root);
int hitungTotalInfo(address root, int start = 0);
int hitungTotal(address root);
int hitungKedalaman(address root, int start);

#endif
```

### bstree.cpp
```C++
#include "bstree.h"

address alokasi(infotype x) {
    address P = new Node;
    if (P != Nil) {
        P->info = x;
        P->left = Nil;
        P->right = Nil;
    }
    return P;
}

void insertNode(address &root, infotype x) {
    if (root == Nil) {
        root = alokasi(x);
    } else {
        if (x < root->info) {
            insertNode(root->left, x);
        } else if (x > root->info) {
            insertNode(root->right, x);
        }
    }
}

address findNode(infotype x, address root) {
    if (root == Nil || root->info == x) {
        return root;
    } else if (x < root->info) {
        return findNode(x, root->left);
    } else {
        return findNode(x, root->right);
    }
}

void printInorder(address root) {
    if (root != Nil) {
        printInorder(root->left);
        cout << root->info << " - ";
        printInorder(root->right);
    }
}

void InOrder(address root) {
    printInorder(root);
}

int hitungJumlahNode(address root) {
    if (root == Nil) {
        return 0;
    } else {
        return 1 + hitungJumlahNode(root->left) + hitungJumlahNode(root->right);
    }
}

int hitungNode(address root) {
    return hitungJumlahNode(root);
}

int hitungTotalInfo(address root, int start) {
    if (root == Nil) {
        return start;
    } else {
        return root->info + hitungTotalInfo(root->left, 0) + hitungTotalInfo(root->right, 0) + start;
    }
}

int hitungTotal(address root) {
    return hitungTotalInfo(root, 0);
}

int hitungKedalaman(address root, int start) {
    if (root == Nil) {
        return start;
    } else {
        int kiri = hitungKedalaman(root->left, start + 1);
        int kanan = hitungKedalaman(root->right, start + 1);
        if (kiri > kanan) {
            return kiri;
        } else {
            return kanan;
        }
    }
}
```

### main.cpp
```C++
#include <iostream>
#include "bstree.h"

using namespace std;

int main() {
    cout << "Hello world!" << endl;
    address root = Nil;
    insertNode(root, 1);
    insertNode(root, 2);
    insertNode(root, 6);
    insertNode(root, 4);
    insertNode(root, 5);
    insertNode(root, 3);
    insertNode(root, 6);
    insertNode(root, 7);
    InOrder(root);
    cout << "\n";
    cout << "kedalaman : " << hitungKedalaman(root, 0) << endl;
    cout << "jumlah node : " << hitungNode(root) << endl;
    cout << "total : " << hitungTotal(root) << endl;
    return 0;
}
```

### Output Unguided 2 :
![Screenshot Output Unguided 2](https://github.com/andistafirza-droid/109082500093_Andhista-Novian-Firzatullah/blob/main/Modul-10/Hasil%20Output/Hasil-Output-2.png)

Pada soal kedua, ADT BST dilengkapi fungsi tambahan untuk memperoleh
beberapa informasi dari tree. hitungJumlahNode menghitung node pada
subtree kiri dan kanan, kemudian menjumlahkannya dengan node yang sedang
diperiksa. hitungTotalInfo menjumlahkan seluruh nilai info yang
tersimpan. Berdasarkan data yang dimasukkan, terdapat 7 node dengan
total nilai 28. Fungsi hitungKedalaman membandingkan hasil kedalaman
dari cabang kiri dan kanan, lalu mengambil nilai yang lebih besar.
Dengan pemanggilan awal start = 0, fungsi pada program menghasilkan
nilai 5 karena perhitungan juga mencapai posisi subtree kosong di bawah
node daun.
### 3. Print tree secara pre-order dan post-order.

### bstree.h
```C++
#ifndef BSTREE_H_INCLUDED
#define BSTREE_H_INCLUDED

#include <iostream>
#define Nil NULL

using namespace std;

typedef int infotype;
typedef struct Node *address;

struct Node {
    infotype info;
    address left;
    address right;
};

address alokasi(infotype x);
void insertNode(address &root, infotype x);
address findNode(infotype x, address root);
void printInorder(address root);
void InOrder(address root);

int hitungJumlahNode(address root);
int hitungNode(address root);
int hitungTotalInfo(address root, int start = 0);
int hitungTotal(address root);
int hitungKedalaman(address root, int start);

void printPreorder(address root);
void PreOrder(address root);
void printPostorder(address root);
void PostOrder(address root);

#endif
```

### bstree.cpp
```C++
#include "bstree.h"

address alokasi(infotype x) {
    address P = new Node;
    if (P != Nil) {
        P->info = x;
        P->left = Nil;
        P->right = Nil;
    }
    return P;
}

void insertNode(address &root, infotype x) {
    if (root == Nil) {
        root = alokasi(x);
    } else {
        if (x < root->info) {
            insertNode(root->left, x);
        } else if (x > root->info) {
            insertNode(root->right, x);
        }
    }
}

address findNode(infotype x, address root) {
    if (root == Nil || root->info == x) {
        return root;
    } else if (x < root->info) {
        return findNode(x, root->left);
    } else {
        return findNode(x, root->right);
    }
}

void printInorder(address root) {
    if (root != Nil) {
        printInorder(root->left);
        cout << root->info << " - ";
        printInorder(root->right);
    }
}

void InOrder(address root) {
    printInorder(root);
}

int hitungJumlahNode(address root) {
    if (root == Nil) {
        return 0;
    } else {
        return 1 + hitungJumlahNode(root->left) + hitungJumlahNode(root->right);
    }
}

int hitungNode(address root) {
    return hitungJumlahNode(root);
}

int hitungTotalInfo(address root, int start) {
    if (root == Nil) {
        return start;
    } else {
        return root->info + hitungTotalInfo(root->left, 0) + hitungTotalInfo(root->right, 0) + start;
    }
}

int hitungTotal(address root) {
    return hitungTotalInfo(root, 0);
}

int hitungKedalaman(address root, int start) {
    if (root == Nil) {
        return start;
    } else {
        int kiri = hitungKedalaman(root->left, start + 1);
        int kanan = hitungKedalaman(root->right, start + 1);
        if (kiri > kanan) {
            return kiri;
        } else {
            return kanan;
        }
    }
}

void printPreorder(address root) {
    if (root != Nil) {
        cout << root->info << " - ";
        printPreorder(root->left);
        printPreorder(root->right);
    }
}

void PreOrder(address root) {
    printPreorder(root);
}

void printPostorder(address root) {
    if (root != Nil) {
        printPostorder(root->left);
        printPostorder(root->right);
        cout << root->info << " - ";
    }
}

void PostOrder(address root) {
    printPostorder(root);
}
```

### main.cpp
```C++
#include <iostream>
#include "bstree.h"

using namespace std;

int main() {
    cout << "Hello world!" << endl;
    address root = Nil;
    insertNode(root, 6);
    insertNode(root, 4);
    insertNode(root, 7);
    insertNode(root, 2);
    insertNode(root, 5);
    insertNode(root, 1);
    insertNode(root, 3);

    cout << "Pre-order  : ";
    PreOrder(root);
    cout << endl;

    cout << "Post-order : ";
    PostOrder(root);
    cout << endl;

    return 0;
}
```
### Output Unguided 3 :
![Screenshot Output Unguided 3](https://github.com/andistafirza-droid/109082500093_Andhista-Novian-Firzatullah/blob/main/Modul-10/Hasil%20Output/Hasil-Output-3.png)

Pada soal ketiga, program menambahkan dua fungsi untuk menampilkan isi
tree dengan urutan kunjungan yang berbeda. Struktur tree dibentuk dengan
nilai 6 sebagai root, kemudian node lainnya ditempatkan mengikuti aturan
BST. Fungsi PreOrder menampilkan root lebih dulu, dilanjutkan subtree
kiri dan kanan, sehingga keluarannya adalah 6 - 4 - 2 - 1 - 3 - 5 - 7 -.
Sebaliknya, PostOrder mengunjungi subtree kiri dan kanan sebelum
mencetak root. Oleh karena itu, hasil yang diperoleh adalah 1 - 3 - 2 -
5 - 4 - 7 - 6 -.

## Kesimpulan
Berdasarkan praktikum Modul 10, dapat dipahami bahwa rekursi dapat
digunakan untuk menyelesaikan proses yang memiliki pola berulang dengan
bantuan kondisi dasar sebagai penghenti. Penerapan konsep tersebut pada
Binary Search Tree membuat operasi seperti penyisipan, pencarian,
penghitungan informasi node, dan traversal dapat ditulis dengan alur
yang terstruktur. BST juga membantu menyimpan data berdasarkan aturan
nilai pada cabang kiri dan kanan. Melalui percobaan, traversal In-order
dapat menampilkan data secara berurutan, sedangkan Pre-order dan
Post-order menghasilkan susunan kunjungan yang berbeda. Dengan demikian,
praktikum ini memberikan pemahaman mengenai cara membangun, mengolah,
dan membaca struktur tree menggunakan linked list serta fungsi rekursif.
## Referensi
\(1\) OpenDSA Project. (2025). Binary Search Trees. Virginia Tech.
https://opendsa.cs.vt.edu/ODSA/Books/duke/cs201/spring-2025/MW/html/BST.html

\(2\) OpenDSA Project. (2025). Binary Tree Traversals. Virginia Tech.
https://opendsa.cs.vt.edu/ODSA/Books/duke/cs201/spring-2025/MW/html/BinaryTreeTraversal.html

\(3\) OpenDSA Project. (2024). Implementing Tree Traversals. Virginia
Tech.
https://opendsa-server.cs.vt.edu/ODSA/Books/pubbook/odsa-all-0013bb43-a12f-4ab3-9b86-73b317f1e37e/fall-2024/Public_OpenDSA_F24/html/WritingTraversals.html