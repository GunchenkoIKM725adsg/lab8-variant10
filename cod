#include <iostream>
#include <vector>
#include <random>
#include <chrono>
using namespace std;

// Перевірка, чи порядковий номер (нумерація з 1) є простим числом
bool isPrimeIndex(int k) { // k >= 1
    if (k < 2) return false;
    if (k == 2) return true;
    if (k % 2 == 0) return false;
    for (int d = 3; d * d <= k; d += 2)
        if (k % d == 0) return false;
    return true;
}

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    const int n = 30;           // розмір масиву
    vector<int> a(n);

    // Генерація даних (детермінована для відтворюваності прикладу у звіті)
    mt19937 rng(42);
    uniform_int_distribution<int> dist(-100, 100);
    for (int i = 0; i < n; ++i) a[i] = dist(rng);

    long long S = 0;
    cout << "Масив a[" << n << "]:\\n";
    for (int i = 0; i < n; ++i) {
        cout << a[i] << (i + 1 == n ? '\\n' : ' ');
        if (isPrimeIndex(i + 1)) S += a[i];   // (i+1) — порядковий номер елемента (1-based)
    }

    cout << "Порядкові номери-прості: ";
    for (int i = 1; i <= n; ++i)
        if (isPrimeIndex(i)) cout << i << ' ';

    cout << "\\nСума елементів на простих порядкових номерах = " << S << "\\n";
    return 0;
}
