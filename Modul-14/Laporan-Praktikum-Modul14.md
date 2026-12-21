# <h1 align="center">Laporan Praktikum Modul 13 -  GRAPH </h1>
<p align="center">Andhista Novian Firzatullah - 109082500092</p>

## Dasar Teori
Dasar Teori

Graph adalah struktur data yang digunakan untuk menggambarkan hubungan antar objek. Objek dinyatakan sebagai vertex (simpul), sedangkan hubungan antar objek dinyatakan sebagai edge (sisi). Secara matematis graph ditulis G = (V, E), dengan V sebagai himpunan vertex dan E sebagai himpunan edge. Susunannya tidak harus berurutan atau bertingkat, sehingga cocok untuk memodelkan peta jalan antarkota, jaringan komputer, dan relasi pertemanan.

A. Jenis dan Istilah pada Graph

Berdasarkan arah sisinya, graph dibedakan menjadi dua. Pada undirected graph, hubungan berlaku timbal balik: jika A terhubung dengan B, maka B juga terhubung dengan A. Pada directed graph, setiap sisi memiliki arah, sehingga jalur dari A ke B tidak menjamin adanya jalur dari B ke A.

Berdasarkan nilai sisinya, terdapat weighted graph dan unweighted graph. Bobot pada weighted graph dapat mewakili jarak, ongkos, atau lama perjalanan.

Beberapa istilah yang sering digunakan antara lain degree (jumlah sisi yang menempel pada suatu simpul), path (rangkaian simpul yang saling terhubung), cycle (lintasan yang kembali ke simpul awal), dan connected component (kelompok simpul yang dapat saling dijangkau pada graph tak berarah).

Tree sebenarnya merupakan bentuk khusus dari graph, yaitu graph tak berarah yang terhubung dan tidak memiliki cycle. Karena itu, tree dengan n simpul selalu mempunyai n−1 sisi, sedangkan graph pada umumnya tidak terikat aturan tersebut.

B. Representasi Graph

Adjacency matrix menyimpan hubungan antar simpul dalam matriks berukuran V × V. Pengecekan hubungan dua simpul dapat dilakukan dengan cepat, tetapi memori yang dibutuhkan besar, terutama jika sisinya sedikit.

Multi linked list menyimpan simpul dalam sebuah list, dan setiap simpul memiliki list sisi menuju tetangganya. Memorinya menyesuaikan jumlah data, serta simpul dan sisi dapat ditambah atau dihapus saat program berjalan.

C. Penelusuran Graph

Breadth First Search (BFS) mengunjungi semua tetangga terdekat lebih dulu, baru berpindah ke lapisan berikutnya. BFS memakai queue dan dapat mencari lintasan dengan jumlah sisi paling sedikit pada unweighted graph.

Depth First Search (DFS) mengikuti satu jalur sejauh mungkin, lalu mundur (backtracking) ketika tidak ada lagi simpul yang belum dikunjungi. DFS dapat diterapkan dengan stack atau rekursi, misalnya untuk mendeteksi cycle.

Kedua metode menandai simpul yang sudah dikunjungi agar tidak diproses berulang.
## Guided #1

### 1. Graph

```C++
file: Graph.h
#ifndef GRAPH_H
#define GRAPH_H
#include <iostream>

using namespace std;

typedef char infoGraph;
typedef struct ElmNode *adrNode;
typedef struct ElmEdge *adrEdge;

struct ElmNode
{
    infoGraph info;
    int visited;
    adrEdge firstEdge;
    adrNode Next;
};

struct ElmEdge
{
    adrNode Node;
    adrEdge Next;
};

struct Graph
{
    adrNode First;
};

void CreateGraph(Graph &G);
adrNode AlokasiNode(infoGraph data);
adrEdge AlokasiEdge(adrNode nodeTujuan);
void InsertNode(Graph &G, infoGraph data);
adrNode FindNode(Graph G, infoGraph data);
void ConnectNode(Graph &G, infoGraph info1, infoGraph info2);
void DisconnectNode(adrNode Node1, adrNode Node2);
void DeleteNode(Graph &G, infoGraph X);
void PrintInfoGraph(Graph G);
void ResetVisited(Graph &G);
void PrintBFS(Graph G, infoGraph StartInfo);
void PrintDFS(Graph G, infoGraph StartInfo);

#endif

file: Graph.cpp
#include "Graph.h"
#include <iostream>
#include <queue> //library queue untuk BFS
#include <stack> //library stack untuk DFS

using namespace std;

// prosedur untuk mengeset first dari graph sebagai NULL
void CreateGraph(Graph &G)
{
    G.First = NULL;
}

// alokasi Node baru
adrNode AlokasiNode(infoGraph data)
{
    adrNode nodeBaru = new ElmNode;
    nodeBaru->info = data;
    nodeBaru->visited = 0; // isinya 0/1
    nodeBaru->firstEdge = NULL;
    nodeBaru->Next = NULL;
    return nodeBaru;
}

// alokasi Edge baru
adrEdge AlokasiEdge(adrNode nodeTujuan)
{
    adrEdge edgeBaru = new ElmEdge;
    edgeBaru->Node = nodeTujuan;
    edgeBaru->Next = NULL;
    return edgeBaru;
}

// Menambahkan Node ke dalam Graph
void InsertNode(Graph &G, infoGraph data)
{
    adrNode nodeBaru = AlokasiNode(data);
    if (G.First == NULL)
    {
        G.First = nodeBaru;
    }
    else
    {
        // konsepnya insert last
        adrNode nodeBantu = G.First;
        while (nodeBantu->Next != NULL)
        {
            nodeBantu = nodeBantu->Next;
        }
        nodeBantu->Next = nodeBaru;
    }
}

// function untuk mencari alamat Node berdasarkan infonya
adrNode FindNode(Graph G, infoGraph data)
{
    adrNode nodeBantu = G.First;
    while (nodeBantu != NULL)
    {
        if (nodeBantu->info == data)
        {
            return nodeBantu;
        }
        nodeBantu = nodeBantu->Next;
    }
    return NULL;
}

// prosedur untuk menghubungkan dua Node (Undirected Graph)
void ConnectNode(Graph &G, infoGraph info1, infoGraph info2)
{
    adrNode node1 = FindNode(G, info1);
    adrNode node2 = FindNode(G, info2);

    if (node1 != NULL && node2 != NULL)
    {
        // Hubungkan node1 ke node2
        adrEdge Edge1 = AlokasiEdge(node2);
        Edge1->Next = node1->firstEdge; // Insert First pada list edge
        node1->firstEdge = Edge1;

        // Hubungkan node2 ke node1 (Karena Undirected/Bolak-balik)
        adrEdge Edge2 = AlokasiEdge(node1);
        Edge2->Next = node2->firstEdge;
        node2->firstEdge = Edge2;
    }
    else
    {
        cout << "Node tidak ditemukan!" << endl;
    }
}

// prosedur untuk memutuskan hubungan dua node
void DisconnectNode(adrNode node1, adrNode node2)
{
    if (node1 != NULL && node2 != NULL)
    {
        adrEdge edgeBantu = node1->firstEdge;
        adrEdge PrevE = NULL;

        // Cari edge yang mengarah ke node2 di dalam list milik node1
        while (edgeBantu != NULL && edgeBantu->Node != node2)
        {
            PrevE = edgeBantu;
            edgeBantu = edgeBantu->Next;
        }

        if (edgeBantu != NULL)
        { // jika Edge ditemukan
            if (PrevE == NULL)
            {
                // Hapus edge pertama
                node1->firstEdge = edgeBantu->Next;
            }
            else
            {
                // Hapus edge di tengah/akhir
                PrevE->Next = edgeBantu->Next;
            }
            delete edgeBantu;
        }
    }
}

// prosedur untuk menghapus Node X beserta semua edge yang berhubungan dengannya
void DeleteNode(Graph &G, infoGraph X)
{
    // 1. Cari Node yang akan dihapus (nodeHapus)
    adrNode nodeHapus = FindNode(G, X);
    if (nodeHapus == NULL)
    {
        cout << "Node tidak ditemukan." << endl;
        return;
    }

    // 2. Hapus semua Edge yang MENGARAH ke nodeHapus (Incoming Edges)
    // cek setiap node di graph, apakah punya edge ke nodeHapus
    adrNode nodeLainnya = G.First;
    while (nodeLainnya != NULL)
    {
        DisconnectNode(nodeLainnya, nodeHapus); // putus hubungan nodeLainnya ke nodeHapus
        nodeLainnya = nodeLainnya->Next;
    }

    // 3. Hapus semua Edge yang KELUAR dari nodeHapus (Outgoing Edges)
    // Deallokasi list edge milik nodeHapus
    adrEdge edgeBantu = nodeHapus->firstEdge;
    while (edgeBantu != NULL)
    {
        adrEdge tempE = edgeBantu;
        edgeBantu = edgeBantu->Next;
        delete tempE;
    }
    nodeHapus->firstEdge = NULL;

    // 4. Hapus nodeHapus dari List Utama Graph
    if (G.First == nodeHapus)
    {
        // jika nodeHapus di awal
        G.First = nodeHapus->Next;
    }
    else
    {
        // jika nodeHapus di tengah/akhir
        adrNode nodeBantu = G.First;
        while (nodeBantu->Next != nodeHapus)
        {
            nodeBantu = nodeBantu->Next;
        }
        nodeBantu->Next = nodeHapus->Next;
    }

    // 5. delete nodeHapus
    delete nodeHapus;
}

// Menampilkan isi Graph (Adjacency List)
void PrintInfoGraph(Graph G)
{
    adrNode nodeBantu = G.First;
    while (nodeBantu != NULL)
    {
        cout << "Node " << nodeBantu->info << " terhubung ke: ";
        adrEdge edgeBantu = nodeBantu->firstEdge;
        while (edgeBantu != NULL)
        {
            cout << edgeBantu->Node->info << " "; // Akses info dari node tujuan
            edgeBantu = edgeBantu->Next;
        }
        cout << endl;
        nodeBantu = nodeBantu->Next;
    }
}

// Reset status visited sebelum traversal
void ResetVisited(Graph &G)
{
    adrNode nodeReset = G.First;
    while (nodeReset != NULL)
    {
        nodeReset->visited = 0;
        nodeReset = nodeReset->Next;
    }
}

// traversal Breadth First Search / BFS (Menggunakan Queue)
void PrintBFS(Graph G, infoGraph StartInfo)
{
    ResetVisited(G);
    adrNode StartNode = FindNode(G, StartInfo);

    if (StartNode == NULL)
        return;

    queue<adrNode> Qyu;

    // Enqueue start
    Qyu.push(StartNode);
    StartNode->visited = 1;

    cout << "BFS Traversal: ";
    while (!Qyu.empty())
    {
        adrNode nodeBantu = Qyu.front();
        Qyu.pop();
        cout << nodeBantu->info << " - ";

        // Cek semua tetangga atau edge nya
        adrEdge edgeBantu = nodeBantu->firstEdge;
        while (edgeBantu != NULL)
        {
            if (edgeBantu->Node->visited == 0)
            {
                edgeBantu->Node->visited = 1;
                Qyu.push(edgeBantu->Node);
            }
            edgeBantu = edgeBantu->Next;
        }
    }
    cout << endl;
}

// Traversal Depth First Search / DFS (Menggunakan Stack)
void PrintDFS(Graph G, infoGraph StartInfo)
{
    ResetVisited(G);
    adrNode StartNode = FindNode(G, StartInfo);

    if (StartNode == NULL)
        return;

    stack<adrNode> Stak;

    Stak.push(StartNode);

    cout << "DFS Traversal: ";
    while (!Stak.empty())
    {
        adrNode nodeBantu = Stak.top();
        Stak.pop();

        if (nodeBantu->visited == 0)
        {
            nodeBantu->visited = 1;
            cout << nodeBantu->info << " - ";

            // masukkan tetangga ke stack
            adrEdge edgeBantu = nodeBantu->firstEdge;
            while (edgeBantu != NULL)
            {
                if (edgeBantu->Node->visited == 0)
                {
                    Stak.push(edgeBantu->Node);
                }
                edgeBantu = edgeBantu->Next;
            }
        }
    }
    cout << endl;
}
file: main.cpp
#include "graph.h"
#include <iostream>
#include <queue>
#include <stack>
using namespace std;

int main()
{
    Graph G;
    CreateGraph(G);

    InsertNode(G, 'A');
    InsertNode(G, 'B');
    InsertNode(G, 'C');
    InsertNode(G, 'D');
    InsertNode(G, 'E');
    InsertNode(G, 'F');

    // Hubungkan antar node
    ConnectNode(G, 'A', 'B');
    ConnectNode(G, 'A', 'D');
    ConnectNode(G, 'B', 'C');
    ConnectNode(G, 'D', 'C');
    ConnectNode(G, 'B', 'E');
    ConnectNode(G, 'C', 'E');
    ConnectNode(G, 'C', 'F');
    ConnectNode(G, 'E', 'F');

    cout << "=== REPRESENTASI ADJACENCY LIST ===" << endl;
    PrintInfoGraph(G);
    cout << endl;

    cout << "=== HASIL TRAVERSAL ==" << endl;
    PrintBFS(G, 'A');
    PrintDFS(G, 'A');
    cout << endl;

    cout << "=== HAPUS NODE E ===" << endl;
    DeleteNode(G, 'E');
    if (FindNode(G, 'E') == NULL)
    {
        cout << "Node E berhasil terhapus" << endl;
    }
    else
    {
        cout << "Node E tidak berhasil terhapus" << endl;
    }
    cout << endl;

    cout << "=== REPRESENTASI ADJACENCY LIST ===" << endl;
    PrintInfoGraph(G);
    cout << endl;

    cout << "=== HASIL TRAVERSAL ===" << endl;
    PrintBFS(G, 'A');
    PrintDFS(G, 'A');
    return 0;
}
```

Program ini merupakan implementasi undirected graph dalam bahasa C++ dengan representasi adjacency list berbasis multi linked list, yang terdiri atas Graph.h (deklarasi struktur dan fungsi), Graph.cpp (implementasi), dan main.cpp (pengujian). Setiap simpul menyimpan data berupa karakter, status kunjungan (visited), daftar sisi yang menuju tetangganya, serta pointer ke simpul berikutnya. Program dapat menambahkan simpul, mencarinya, menghubungkan atau memutus hubungan antarsimpul, menghapus simpul beserta seluruh sisi terkait, dan menampilkan adjacency list. Penelusuran dilakukan dengan BFS menggunakan queue untuk mengunjungi simpul secara melebar dan DFS menggunakan stack untuk menyusuri satu jalur sedalam mungkin. Pada main.cpp, dibuat graph dengan simpul A sampai F, ditampilkan hubungan dan hasil penelusurannya dari simpul A, lalu simpul E dihapus dan graph ditampilkan kembali untuk melihat perubahannya.

## Unguided 

### 1. Buatlah ADT Graph tidak berarah file “graph.h”. Buatlah implementasi ADT Graph pada file “graph.cpp” dan cobalah hasil implementasi ADT pada file “main.cpp”.

```C++
file: Graph.h
#ifndef GRAPH_H_INCLUDED
#define GRAPH_H_INCLUDED

#include <iostream>

using namespace std;

typedef char infoGraph;
typedef struct ElmNode *adrNode;
typedef struct ElmEdge *adrEdge;

struct ElmNode {
    infoGraph info;
    int visited;
    adrEdge firstEdge;
    adrNode Next;
};

struct ElmEdge {
    adrNode Node;
    adrEdge Next;
};

struct Graph {
    adrNode first;
};

void CreateGraph(Graph &G);
adrNode AlokasiNode(infoGraph X);
adrEdge AlokasiEdge(adrNode N);
void InsertNode(Graph &G, infoGraph X);
adrNode FindNode(Graph G, infoGraph X);
void ConnectNode(adrNode &N1, adrNode &N2);
void PrintInfoGraph(Graph G);

#endif
file: Grafh.cpp
#include "graph.h"

void CreateGraph(Graph &G) {
    G.first = NULL;
}

adrNode AlokasiNode(infoGraph X) {
    adrNode P = new ElmNode;
    P->info = X;
    P->visited = 0;
    P->firstEdge = NULL;
    P->Next = NULL;
    return P;
}

adrEdge AlokasiEdge(adrNode N) {
    adrEdge E = new ElmEdge;
    E->Node = N;
    E->Next = NULL;
    return E;
}

void InsertNode(Graph &G, infoGraph X) {
    adrNode P = AlokasiNode(X);
    if (G.first == NULL) {
        G.first = P;
    } else {
        adrNode bantu = G.first;
        while (bantu->Next != NULL) {
            bantu = bantu->Next;
        }
        bantu->Next = P;
    }
}

adrNode FindNode(Graph G, infoGraph X) {
    adrNode bantu = G.first;
    while (bantu != NULL) {
        if (bantu->info == X) {
            return bantu;
        }
        bantu = bantu->Next;
    }
    return NULL;
}

void ConnectNode(adrNode &N1, adrNode &N2) {
    if (N1 != NULL && N2 != NULL) {
        adrEdge edge1 = AlokasiEdge(N2);
        edge1->Next = N1->firstEdge;
        N1->firstEdge = edge1;

        adrEdge edge2 = AlokasiEdge(N1);
        edge2->Next = N2->firstEdge;
        N2->firstEdge = edge2;
    }
}

void PrintInfoGraph(Graph G) {
    adrNode bantu = G.first;
    while (bantu != NULL) {
        cout << "Node " << bantu->info << " terhubung dengan: ";
        adrEdge edgeBantu = bantu->firstEdge;
        if (edgeBantu == NULL) {
            cout << "(tidak ada)";
        } else {
            while (edgeBantu != NULL) {
                cout << edgeBantu->Node->info;
                if (edgeBantu->Next != NULL) {
                    cout << ", ";
                }
                edgeBantu = edgeBantu->Next;
            }
        }
        cout << endl;
        bantu = bantu->Next;
    }
}

file: main.cpp
#include "Graph.h"

int main() {
    Graph G;
    CreateGraph(G);

    InsertNode(G, 'A');
    InsertNode(G, 'B');
    InsertNode(G, 'C');
    InsertNode(G, 'D');
    InsertNode(G, 'E');
    InsertNode(G, 'F');
    InsertNode(G, 'G');
    InsertNode(G, 'H');

    adrNode A = FindNode(G, 'A');
    adrNode B = FindNode(G, 'B');
    adrNode C = FindNode(G, 'C');
    adrNode D = FindNode(G, 'D');
    adrNode E = FindNode(G, 'E');
    adrNode F = FindNode(G, 'F');
    adrNode GNode = FindNode(G, 'G');
    adrNode H = FindNode(G, 'H');

    ConnectNode(A, B);
    ConnectNode(A, C);
    ConnectNode(B, D);
    ConnectNode(B, E);
    ConnectNode(C, F);
    ConnectNode(C, GNode);
    ConnectNode(D, H);
    ConnectNode(E, H);
    ConnectNode(F, H);
    ConnectNode(GNode, H);

    cout << "=== REPRESENTASI GRAPH (GAMBAR 14-14) ===" << endl;
    PrintInfoGraph(G);

    return 0;
}
```



### Output Unguided 1 :
![Screenshot Output Unguided 1](https://github.com/andistafirza-droid/109082500093_Andhista-Novian-Firzatullah/blob/main/Modul-13/Hasil%20Output/Output-Unguided-1.png)

PProgram ini merupakan implementasi struktur data Multi Linked List (MLL) menggunakan bahasa C++ yang terdiri dari tiga file, yaitu mll.h, mll.cpp, dan main.cpp. File mll.h berisi deklarasi struktur data, tipe pointer, serta fungsi-fungsi yang diperlukan, sedangkan mll.cpp berisi implementasi fungsi untuk mengelola list induk dan list anak. Struktur parent digunakan untuk menyimpan data utama, sementara child berfungsi sebagai tempat menyimpan data yang terhubung dengan parent tertentu. Program ini memiliki beberapa operasi, seperti inisialisasi list, alokasi dan dealokasi memori, penyisipan data menggunakan insertFirst, insertLast, dan insertAfter, serta penghapusan data menggunakan delFirst, delLast, delAfter, dan delp. Selain itu, terdapat fungsi pencarian menggunakan findElm, pengecekan keberadaan node melalui fFindElm, pencarian elemen sebelumnya dengan findBefore, serta fungsi untuk menampilkan dan menghitung jumlah elemen pada list induk maupun anak. Pada file main.cpp, seluruh fungsi tersebut diuji menggunakan data berupa angka untuk menunjukkan proses penambahan, pencarian, penghapusan, dan penghitungan jumlah node. Program juga menyediakan fungsi delAll untuk menghapus seluruh data induk beserta anak-anaknya sehingga list kembali dalam keadaan kosong.

### 2. Buatlah prosedur untuk menampilkan hasil penelusuran DFS. prosedur PrintDFS (Graph G, adrNode N);

```C++
file: Graph.h
#ifndef GRAPH_H_INCLUDED
#define GRAPH_H_INCLUDED

#include <iostream>

using namespace std;

typedef char infoGraph;
typedef struct ElmNode *adrNode;
typedef struct ElmEdge *adrEdge;

struct ElmNode {
    infoGraph info;
    int visited;
    adrEdge firstEdge;
    adrNode Next;
};

struct ElmEdge {
    adrNode Node;
    adrEdge Next;
};

struct Graph {
    adrNode first;
};

void CreateGraph(Graph &G);
adrNode AlokasiNode(infoGraph X);
adrEdge AlokasiEdge(adrNode N);
void InsertNode(Graph &G, infoGraph X);
adrNode FindNode(Graph G, infoGraph X);
void ConnectNode(adrNode &N1, adrNode &N2);
void PrintInfoGraph(Graph G);
void ResetVisited(Graph G);
void PrintDFS(Graph G, adrNode N);

#endif
file: Graph.cpp
#include "Graph.h"

void CreateGraph(Graph &G) {
    G.first = NULL;
}

adrNode AlokasiNode(infoGraph X) {
    adrNode P = new ElmNode;
    P->info = X;
    P->visited = 0;
    P->firstEdge = NULL;
    P->Next = NULL;
    return P;
}

adrEdge AlokasiEdge(adrNode N) {
    adrEdge E = new ElmEdge;
    E->Node = N;
    E->Next = NULL;
    return E;
}

void InsertNode(Graph &G, infoGraph X) {
    adrNode P = AlokasiNode(X);
    if (G.first == NULL) {
        G.first = P;
    } else {
        adrNode bantu = G.first;
        while (bantu->Next != NULL) {
            bantu = bantu->Next;
        }
        bantu->Next = P;
    }
}

adrNode FindNode(Graph G, infoGraph X) {
    adrNode bantu = G.first;
    while (bantu != NULL) {
        if (bantu->info == X) {
            return bantu;
        }
        bantu = bantu->Next;
    }
    return NULL;
}

void ConnectNode(adrNode &N1, adrNode &N2) {
    if (N1 != NULL && N2 != NULL) {
        adrEdge edge1 = AlokasiEdge(N2);
        edge1->Next = N1->firstEdge;
        N1->firstEdge = edge1;

        adrEdge edge2 = AlokasiEdge(N1);
        edge2->Next = N2->firstEdge;
        N2->firstEdge = edge2;
    }
}

void PrintInfoGraph(Graph G) {
    adrNode bantu = G.first;
    while (bantu != NULL) {
        cout << "Node " << bantu->info << " terhubung dengan: ";
        adrEdge edgeBantu = bantu->firstEdge;
        if (edgeBantu == NULL) {
            cout << "(tidak ada)";
        } else {
            while (edgeBantu != NULL) {
                cout << edgeBantu->Node->info;
                if (edgeBantu->Next != NULL) {
                    cout << ", ";
                }
                edgeBantu = edgeBantu->Next;
            }
        }
        cout << endl;
        bantu = bantu->Next;
    }
}

void ResetVisited(Graph G) {
    adrNode bantu = G.first;
    while (bantu != NULL) {
        bantu->visited = 0;
        bantu = bantu->Next;
    }
}

void PrintDFS(Graph G, adrNode N) {
    if (N == NULL || N->visited == 1) {
        return;
    }

    N->visited = 1;
    cout << N->info << " ";

    adrEdge edgeBantu = N->firstEdge;
    while (edgeBantu != NULL) {
        if (edgeBantu->Node != NULL && edgeBantu->Node->visited == 0) {
            PrintDFS(G, edgeBantu->Node);
        }
        edgeBantu = edgeBantu->Next;
    }
}
file: main.cpp
#ifndef GRAPH_H_INCLUDED
#define GRAPH_H_INCLUDED

#include <iostream>

using namespace std;

typedef char infoGraph;
typedef struct ElmNode *adrNode;
typedef struct ElmEdge *adrEdge;

struct ElmNode {
    infoGraph info;
    int visited;
    adrEdge firstEdge;
    adrNode Next;
};

struct ElmEdge {
    adrNode Node;
    adrEdge Next;
};

struct Graph {
    adrNode first;
};

void CreateGraph(Graph &G);
adrNode AlokasiNode(infoGraph X);
adrEdge AlokasiEdge(adrNode N);
void InsertNode(Graph &G, infoGraph X);
adrNode FindNode(Graph G, infoGraph X);
void ConnectNode(adrNode &N1, adrNode &N2);
void PrintInfoGraph(Graph G);
void ResetVisited(Graph G);
void PrintDFS(Graph G, adrNode N);

#endif
```



### Output Unguided 2 :
![Screenshot Output Unguided 2](https://github.com/andistafirza-droid/109082500093_Andhista-Novian-Firzatullah/blob/main/Modul-13/Hasil%20Output/Output-Unguided-2.png)

Program ini merupakan implementasi Circular Single Linked List menggunakan bahasa C++. Program digunakan untuk menyimpan dan mengelola data mahasiswa yang terdiri dari nama, NIM, jenis kelamin, dan IPK. Struktur circular linked list membuat setiap elemen saling terhubung melalui pointer next, sehingga elemen terakhir akan menunjuk kembali ke elemen pertama. Program dibagi menjadi tiga file, yaitu circular.h untuk mendefinisikan struktur data dan fungsi, circular.cpp untuk menjalankan proses seperti menambahkan data di awal, akhir, atau setelah elemen tertentu, menghapus data, mencari mahasiswa berdasarkan NIM, serta menampilkan seluruh data. Sementara itu, main.cpp digunakan untuk menguji fungsi-fungsi tersebut dengan memasukkan beberapa data mahasiswa, seperti Danu, Fahmi, Bobi, Ali, Gita, Cindi, Eli, dan Hilmi. Melalui program ini, kita dapat memahami cara kerja Circular Single Linked List dalam mengelola data secara dinamis dan melingkar.

### 3. Buatlah prosedur untuk menampilkanhasil penelusuran DFS. prosedur PrintBFS (Graph G, adrNode N);

```C++
file: Graph.h
#ifndef GRAPH_H_INCLUDED
#define GRAPH_H_INCLUDED

#include <iostream>

using namespace std;

typedef char infoGraph;
typedef struct ElmNode *adrNode;
typedef struct ElmEdge *adrEdge;

struct ElmNode {
    infoGraph info;
    int visited;
    adrEdge firstEdge;
    adrNode Next;
};

struct ElmEdge {
    adrNode Node;
    adrEdge Next;
};

struct Graph {
    adrNode first;
};

void CreateGraph(Graph &G);
adrNode AlokasiNode(infoGraph X);
adrEdge AlokasiEdge(adrNode N);
void InsertNode(Graph &G, infoGraph X);
adrNode FindNode(Graph G, infoGraph X);
void ConnectNode(adrNode &N1, adrNode &N2);
void PrintInfoGraph(Graph G);
void ResetVisited(Graph G);
void PrintDFS(Graph G, adrNode N);
void PrintBFS(Graph G, adrNode N);

#endif
file: Graph.cpp
#include "Graph.h"

void CreateGraph(Graph &G) {
    G.first = NULL;
}

adrNode AlokasiNode(infoGraph X) {
    adrNode P = new ElmNode;
    P->info = X;
    P->visited = 0;
    P->firstEdge = NULL;
    P->Next = NULL;
    return P;
}

adrEdge AlokasiEdge(adrNode N) {
    adrEdge E = new ElmEdge;
    E->Node = N;
    E->Next = NULL;
    return E;
}

void InsertNode(Graph &G, infoGraph X) {
    adrNode P = AlokasiNode(X);
    if (G.first == NULL) {
        G.first = P;
    } else {
        adrNode bantu = G.first;
        while (bantu->Next != NULL) {
            bantu = bantu->Next;
        }
        bantu->Next = P;
    }
}

adrNode FindNode(Graph G, infoGraph X) {
    adrNode bantu = G.first;
    while (bantu != NULL) {
        if (bantu->info == X) {
            return bantu;
        }
        bantu = bantu->Next;
    }
    return NULL;
}

void ConnectNode(adrNode &N1, adrNode &N2) {
    if (N1 != NULL && N2 != NULL) {
        adrEdge edge1 = AlokasiEdge(N2);
        edge1->Next = N1->firstEdge;
        N1->firstEdge = edge1;

        adrEdge edge2 = AlokasiEdge(N1);
        edge2->Next = N2->firstEdge;
        N2->firstEdge = edge2;
    }
}

void PrintInfoGraph(Graph G) {
    adrNode bantu = G.first;
    while (bantu != NULL) {
        cout << "Node " << bantu->info << " terhubung dengan: ";
        adrEdge edgeBantu = bantu->firstEdge;
        if (edgeBantu == NULL) {
            cout << "(tidak ada)";
        } else {
            while (edgeBantu != NULL) {
                cout << edgeBantu->Node->info;
                if (edgeBantu->Next != NULL) {
                    cout << ", ";
                }
                edgeBantu = edgeBantu->Next;
            }
        }
        cout << endl;
        bantu = bantu->Next;
    }
}

void ResetVisited(Graph G) {
    adrNode bantu = G.first;
    while (bantu != NULL) {
        bantu->visited = 0;
        bantu = bantu->Next;
    }
}

void PrintDFS(Graph G, adrNode N) {
    if (N == NULL || N->visited == 1) {
        return;
    }

    N->visited = 1;
    cout << N->info << " ";

    adrEdge edgeBantu = N->firstEdge;
    while (edgeBantu != NULL) {
        if (edgeBantu->Node != NULL && edgeBantu->Node->visited == 0) {
            PrintDFS(G, edgeBantu->Node);
        }
        edgeBantu = edgeBantu->Next;
    }
}

void PrintBFS(Graph G, adrNode N) {
    if (N == NULL) {
        return;
    }

    const int MAX_QUEUE = 100;
    adrNode queueArr[MAX_QUEUE];
    int front = 0;
    int rear = 0;

    N->visited = 1;
    queueArr[rear++] = N;

    while (front < rear) {
        adrNode current = queueArr[front++];
        cout << current->info << " ";

        adrEdge edgeBantu = current->firstEdge;
        while (edgeBantu != NULL) {
            if (edgeBantu->Node != NULL && edgeBantu->Node->visited == 0) {
                edgeBantu->Node->visited = 1;
                if (rear < MAX_QUEUE) {
                    queueArr[rear++] = edgeBantu->Node;
                }
            }
            edgeBantu = edgeBantu->Next;
        }
    }
}
file: main.cpp
#include "graph.h"

int main() {
    Graph G;
    CreateGraph(G);

    InsertNode(G, 'A');
    InsertNode(G, 'B');
    InsertNode(G, 'C');
    InsertNode(G, 'D');
    InsertNode(G, 'E');
    InsertNode(G, 'F');
    InsertNode(G, 'G');
    InsertNode(G, 'H');

    adrNode A = FindNode(G, 'A');
    adrNode B = FindNode(G, 'B');
    adrNode C = FindNode(G, 'C');
    adrNode D = FindNode(G, 'D');
    adrNode E = FindNode(G, 'E');
    adrNode F = FindNode(G, 'F');
    adrNode GNode = FindNode(G, 'G');
    adrNode H = FindNode(G, 'H');

    ConnectNode(A, B);
    ConnectNode(A, C);
    ConnectNode(B, D);
    ConnectNode(B, E);
    ConnectNode(C, F);
    ConnectNode(C, GNode);
    ConnectNode(D, H);
    ConnectNode(E, H);
    ConnectNode(F, H);
    ConnectNode(GNode, H);

    cout << "=== REPRESENTASI GRAPH (GAMBAR 14-14) ===" << endl;
    PrintInfoGraph(G);
    cout << endl;

    ResetVisited(G);
    cout << "=== PENELUSURAN DFS MULAI DARI NODE A ===" << endl;
    PrintDFS(G, A);
    cout << endl << endl;

    ResetVisited(G);
    cout << "=== PENELUSURAN BFS MULAI DARI NODE A ===" << endl;
    PrintBFS(G, A);
    cout << endl;

    return 0;
}
```



### Output Unguided 3 :
![Screenshot Output Unguided 3](https://github.com/andistafirza-droid/109082500093_Andhista-Novian-Firzatullah/blob/main/Modul-13/Hasil%20Output/Output-Unguided-2.png)

Program ini merupakan implementasi Circular Single Linked List menggunakan bahasa C++. Program digunakan untuk menyimpan dan mengelola data mahasiswa yang terdiri dari nama, NIM, jenis kelamin, dan IPK. Struktur circular linked list membuat setiap elemen saling terhubung melalui pointer next, sehingga elemen terakhir akan menunjuk kembali ke elemen pertama. Program dibagi menjadi tiga file, yaitu circular.h untuk mendefinisikan struktur data dan fungsi, circular.cpp untuk menjalankan proses seperti menambahkan data di awal, akhir, atau setelah elemen tertentu, menghapus data, mencari mahasiswa berdasarkan NIM, serta menampilkan seluruh data. Sementara itu, main.cpp digunakan untuk menguji fungsi-fungsi tersebut dengan memasukkan beberapa data mahasiswa, seperti Danu, Fahmi, Bobi, Ali, Gita, Cindi, Eli, dan Hilmi. Melalui program ini, kita dapat memahami cara kerja Circular Single Linked List dalam mengelola data secara dinamis dan melingkar.

## Kesimpulan
Berdasarkan keseluruhan program yang telah dibuat, dapat disimpulkan bahwa Linked List merupakan salah satu struktur data yang digunakan untuk menyimpan dan mengelola data secara dinamis dengan bantuan pointer. Terdapat beberapa jenis Linked List yang dipelajari, seperti Single Linked List, Double Linked List, Multi Linked List, dan Circular Single Linked List. Masing-masing memiliki cara kerja dan hubungan antar elemen yang berbeda. Single Linked List menghubungkan elemen melalui satu arah, Double Linked List memiliki hubungan dua arah, Multi Linked List memungkinkan adanya hubungan antara data induk dan data anak, sedangkan Circular Single Linked List menghubungkan elemen terakhir kembali ke elemen pertama. Melalui implementasi program menggunakan C++, kita dapat memahami penerapan operasi dasar seperti menambahkan, menghapus, mencari, dan menampilkan data. Dengan mempelajari berbagai jenis Linked List tersebut, kita dapat mengetahui bagaimana memilih struktur data yang sesuai dengan kebutuhan pengelolaan data dalam suatu program.
## Referensi
\(1\) Pai, G. A. V. (2023). Linked Lists. Dalam A Textbook of Data Structures and Algorithms 1. Wiley. https://doi.org/10.1002/9781394192076.ch6