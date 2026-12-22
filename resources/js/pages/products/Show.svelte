<script lang="ts">
    import { Link } from '@inertiajs/svelte';
    import AppHead from '@/components/AppHead.svelte';
    import { Button } from '@/components/ui/button';

    type Props = {
        product: {
            id: string;
            name: string;
            sku: string;
            description: string | null;
            price: string;
            stock: number;
            is_active: boolean;
            category: {
                id: string | null;
                name: string | null;
                slug: string | null;
            };
            created_at: string | null;
            updated_at: string | null;
        };
    };

    let { product }: Props = $props();

    const formatDate = (value: string | null) =>
        value
            ? new Date(value).toLocaleString('id-ID', {
                  dateStyle: 'long',
                  timeStyle: 'short',
              })
            : '-';
</script>

<AppHead title={`Detail ${product.name}`} />

<div class="mx-auto w-full max-w-4xl space-y-6 p-6 lg:p-8">
    <div class="flex flex-col gap-4 sm:flex-row sm:items-center sm:justify-between">
        <div>
            <p class="text-sm text-muted-foreground">Detail Produk</p>
            <h1 class="mt-1 text-2xl font-semibold">{product.name}</h1>
        </div>
        <div class="flex gap-2">
            <Link href="/products">
                <Button variant="outline">Kembali</Button>
            </Link>
            <Link href={`/products/${product.id}/edit`}>
                <Button>Edit Produk</Button>
            </Link>
        </div>
    </div>

    <div class="overflow-hidden rounded-xl border bg-card shadow-sm">
        <div class="grid grid-cols-1 md:grid-cols-2">
            <div class="border-b p-6 md:border-r">
                <p class="text-sm text-muted-foreground">Nama Produk</p>
                <p class="mt-2 font-medium">{product.name}</p>
            </div>
            <div class="border-b p-6">
                <p class="text-sm text-muted-foreground">SKU</p>
                <p class="mt-2 font-medium">{product.sku}</p>
            </div>
            <div class="border-b p-6 md:border-r">
                <p class="text-sm text-muted-foreground">Kategori</p>
                <p class="mt-2 font-medium">{product.category.name ?? '-'}</p>
                {#if product.category.slug}
                    <p class="mt-1 text-xs text-muted-foreground">
                        {product.category.slug}
                    </p>
                {/if}
            </div>
            <div class="border-b p-6">
                <p class="text-sm text-muted-foreground">Status</p>
                <span
                    class={product.is_active
                        ? 'mt-2 inline-flex rounded-full bg-emerald-500/15 px-2.5 py-1 text-xs font-medium text-emerald-600 dark:text-emerald-400'
                        : 'mt-2 inline-flex rounded-full bg-muted px-2.5 py-1 text-xs font-medium text-muted-foreground'}
                >
                    {product.is_active ? 'Aktif' : 'Nonaktif'}
                </span>
            </div>
            <div class="border-b p-6 md:border-r">
                <p class="text-sm text-muted-foreground">Harga</p>
                <p class="mt-2 font-medium">
                    Rp {Number(product.price).toLocaleString('id-ID')}
                </p>
            </div>
            <div class="border-b p-6">
                <p class="text-sm text-muted-foreground">Stok</p>
                <p class="mt-2 font-medium">{product.stock}</p>
            </div>
            <div class="p-6 md:col-span-2">
                <p class="text-sm text-muted-foreground">Deskripsi</p>
                <p class="mt-2 whitespace-pre-line leading-7">
                    {product.description || '-'}
                </p>
            </div>
        </div>
    </div>

    <div class="grid gap-4 text-sm sm:grid-cols-2">
        <div class="rounded-lg border p-4">
            <p class="text-muted-foreground">UUID Produk</p>
            <p class="mt-1 break-all font-mono text-xs">{product.id}</p>
        </div>
        <div class="rounded-lg border p-4">
            <p class="text-muted-foreground">Terakhir diperbarui</p>
            <p class="mt-1">{formatDate(product.updated_at)}</p>
        </div>
    </div>
</div>
