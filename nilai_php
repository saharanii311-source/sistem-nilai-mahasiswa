<?php
// nilai_siswa.php

$daftarSiswa = [
    ["nama" => "saharani habsi", "nim" => "2024150126", "kelas" => "TI-2", "harian" => [85, 90, 80], "uts" => 88, "uas" => 92],
    ["nama" => "alif ramadani", "nim" => "2024150101", "kelas" => "TI-2", "harian" => [70, 75, 60], "uts" => 65, "uas" => 70],
    ["nama" => "bunga citra", "nim" => "2024150105", "kelas" => "TI-1", "harian" => [90, 95, 90], "uts" => 92, "uas" => 95],
    ["nama" => "budi tedjo", "nim" => "2024150110", "kelas" => "TI-3", "harian" => [60, 50, 55], "uts" => 60, "uas" => 58],
    ["nama" => "eka saputra", "nim" => "2024150112", "kelas" => "TI-2", "harian" => [80, 80, 85], "uts" => 75, "uas" => 80],
    ["nama" => "fanya riska", "nim" => "2024150115", "kelas" => "TI-1", "harian" => [75, 70, 80], "uts" => 78, "uas" => 75],
    ["nama" => "gilang ramadhan", "nim" => "2024150120", "kelas" => "TI-3", "harian" => [40, 50, 45], "uts" => 50, "uas" => 55],
    ["nama" => "hana mulyani", "nim" => "2024150122", "kelas" => "TI-2", "harian" => [88, 85, 90], "uts" => 85, "uas" => 88],
    ["nama" => "indra jaya", "nim" => "2024150128", "kelas" => "TI-1", "harian" => [100, 95, 98], "uts" => 95, "uas" => 97],
    ["nama" => "jonathan abinaya", "nim" => "2024150130", "kelas" => "TI-3", "harian" => [65, 70, 75], "uts" => 70, "uas" => 72],
];


$hitungRataHarian = fn(array $nilai) => array_sum($nilai) / count($nilai);

function hitungNilaiAkhir(float $rataHarian, float $uts, float $uas): float {
    // Bobot: Harian 30%, UTS 30%, UAS 40%
    return ($rataHarian * 0.3) + ($uts * 0.3) + ($uas * 0.4);
}

function konversiGrade($nilai) {
    if ($nilai >= 85) {
        return "A";
    } elseif ($nilai >= 75) {
        return "B";
    } elseif ($nilai >= 65) {
        return "C";
    } elseif ($nilai >= 50) {
        return "D";
    } else {
        
        return "E";
    }
}

function formatNama(string $nama): string {
    return ucwords(strtolower($nama));
}

function cariSiswa(array $data, string $keyword): array {
    return array_filter($data, fn($s) => str_contains(strtolower($s['nama']), strtolower($keyword)));
}

$lulusCount = 0;
$totalNilaiKelas = 0;
?>

<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <title>Sistem Nilai Mahasiswa UNSIQ</title>
    <style>
        body { font-family: sans-serif; margin: 40px; background: #f9f9f9; }
        table { width: 100%; border-collapse: collapse; background: #fff; margin-bottom: 20px; }
        th, td { border: 1px solid #ddd; padding: 12px; text-align: left; }
        th { background: #ff0099; color: white; }
        .lulus { color: green; font-weight: bold; }
        .tidak-lulus { color: red; font-weight: bold; }
        .statistik { background: #fff; padding: 20px; border: 1px solid #ddd; border-radius: 8px; }
    </style>
</head>
<body>

    <h2>Daftar Nilai Mahasiswa Teknik Informatika</h2>
    
    <table>
        <thead>
            <tr>
                <th>NIM</th>
                <th>Nama</th>
                <th>Kelas</th>
                <th>Rata Harian</th>
                <th>UTS</th>
                <th>UAS</th>
                <th>Nilai Akhir</th>
                <th>Grade</th>
                <th>Status</th>
            </tr>
        </thead>
        <tbody>
            <?php foreach ($daftarSiswa as $s) : 
                $rataHarian = $hitungRataHarian($s['harian']);
                // Named Arguments (Fitur PHP 8.0)
                $nAkhir = hitungNilaiAkhir(uts: $s['uts'], uas: $s['uas'], rataHarian: $rataHarian);
                $grade = konversiGrade($nAkhir);
                $isLulus = $nAkhir >= 65;
                if ($isLulus) $lulusCount++;
                $totalNilaiKelas += $nAkhir;
            ?>
            <tr>
                <td><?= $s['nim'] ?></td>
                <td><?= formatNama($s['nama']) ?></td>
                <td><?= $s['kelas'] ?></td>
                <td><?= number_format($rataHarian, 1) ?></td>
                <td><?= $s['uts'] ?></td>
                <td><?= $s['uas'] ?></td>
                <td><?= number_format($nAkhir, 1) ?></td>
                <td><?= $grade ?></td>
                <td class="<?= $isLulus ? 'lulus' : 'tidak-lulus' ?>">
                    <?= $isLulus ? 'LULUS' : 'TIDAK LULUS' ?>
                </td>
            </tr>
            <?php endforeach; ?>
        </tbody>
    </table>

    <div class="statistik">
        <h3>Statistik Kelas</h3>
        <p>Total Siswa: <?= count($daftarSiswa) ?></p>
        <p>Jumlah Lulus: <strong><?= $lulusCount ?></strong></p>
        <p>Jumlah Tidak Lulus: <strong><?= count($daftarSiswa) - $lulusCount ?></strong></p>
        <p>Rata-rata Nilai Kelas: <strong><?= number_format($totalNilaiKelas / count($daftarSiswa), 1) ?></strong></p>
    </div>

</body>
</html>
