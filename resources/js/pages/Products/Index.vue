<script setup lang="ts">
import AppLayout from '@/layouts/AppLayout.vue';
import { type BreadcrumbItem } from '@/types';
import { Head, Link, router, usePage } from '@inertiajs/vue3';
import { Check } from 'lucide-vue-next';
import {
  Table,
  TableBody,
  TableCaption,
  TableCell,
  TableFooter,
  TableHead,
  TableHeader,
  TableRow,
} from '@/components/ui/table';
import {
  Alert,
  AlertDescription,
  AlertTitle,
} from '@/components/ui/alert'
import Button from '@/components/ui/button/Button.vue';

const breadcrumbs: BreadcrumbItem[] = [
    {
        title: 'Products',
        href: '/products',
    },
];

import { type SharedData } from '@/types';

const page = usePage<SharedData>();

const handleDelete = (id: number) => {
    if(confirm('Do you want to delete this product?')){
        router.delete(route('products.destroy', {id}));
    }
}

interface Product {
    id: number;
    name: string;
    price: number;
    description: string;
}

interface Props {
    products: Product[];
}

const props = defineProps<Props>()
</script>

<template>
    <Head title="Products" />

    <AppLayout :breadcrumbs="breadcrumbs">
        <div class="p-4">
            <div v-if="page.props.flash?.message" class="alert">
                <Alert class="bg-green-200 mb-3">
                <Check class="h-4 w-4 bg-green-600" /> <AlertTitle class="text-green-600">Notification</AlertTitle>
                <AlertDescription class="text-green-600">{{ page.props.flash.message }}</AlertDescription>
                </Alert>
            </div>
            <div><Link :href="route('products.create')"><Button class="mb-2">Add Product</Button></Link></div>
            <div>
                <Table>
                    <TableHeader>
                    <TableRow>
                        <TableHead class="w-[100px]">ID</TableHead>
                        <TableHead>Name</TableHead>
                        <TableHead>Price</TableHead>
                        <TableHead>Description</TableHead>
                        <TableHead class="text-center">Action</TableHead>
                    </TableRow>
                    </TableHeader>
                    <TableBody>
                    <TableRow v-for="product in props.products" :key="product.id">
                        <TableCell>{{product.id}}</TableCell>
                        <TableCell>{{ product.name }}</TableCell>
                        <TableCell>{{ product.price }}</TableCell>
                        <TableCell>{{product.description}}</TableCell>
                        <TableCell class="text-center space-x-2">
                            <Link :href="route('products.edit', {id: product.id})"><Button class="bg-slate-600">Edit</Button></Link>
                            <Button class="bg-red-600" @click="handleDelete(product.id)">Delete</Button>
                        </TableCell>
                    </TableRow>
                    </TableBody>
                </Table>
            </div>
        </div>
    </AppLayout>
</template>
