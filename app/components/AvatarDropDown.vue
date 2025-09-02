<script setup lang="ts">
import {
  Avatar,
  AvatarImage,
  AvatarFallback,
} from '@/components/ui/avatar'

import {
  DropdownMenu,
  DropdownMenuTrigger,
  DropdownMenuContent,
  DropdownMenuItem,
  DropdownMenuLabel,
  DropdownMenuSeparator,
} from '@/components/ui/dropdown-menu'

const user = {
  name: 'Ahmed Samir',
  avatar: '/avatar-profile.png',
}
</script>

<template>
  <DropdownMenu>
    <DropdownMenuTrigger as-child>
      <Avatar class="cursor-pointer">
        <AvatarImage :src="user.avatar" alt="avatar profile" />
        <AvatarFallback>
          {{ user.name.split(' ').map(w => w[0]).join('') }}
        </AvatarFallback>
      </Avatar>
    </DropdownMenuTrigger>

    <DropdownMenuContent align="end" class="w-48 text-center">
      <DropdownMenuLabel>
        {{ user.name }}
      </DropdownMenuLabel>
      <DropdownMenuSeparator />
      <DropdownMenuItem class="text-red-500 cursor-pointer text-center">
        Sign Out
      </DropdownMenuItem>
    </DropdownMenuContent>
  </DropdownMenu>
</template>
