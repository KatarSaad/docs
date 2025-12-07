# 🏗️ CXUP CRM - SOFTWARE ARCHITECTURE
## NESTJS + REACT | CONSISTENT DEVELOPMENT PATTERNS

> **Clean Architecture | DDD | SOLID | Type-Safe | Scalable**

---

## 📁 PROJECT STRUCTURE

### Backend (NestJS) - Monorepo Structure

```
cxup-backend/
├── apps/
│   ├── api/                    # Main API Gateway
│   ├── auth-service/           # Authentication microservice
│   ├── contact-service/        # Contact management
│   ├── deal-service/           # Deal pipeline
│   └── worker/                 # Background jobs
├── libs/
│   ├── common/                 # Shared utilities
│   │   ├── decorators/
│   │   ├── filters/
│   │   ├── guards/
│   │   ├── interceptors/
│   │   ├── pipes/
│   │   └── utils/
│   ├── database/               # Database module
│   │   ├── prisma/
│   │   └── migrations/
│   ├── config/                 # Configuration
│   └── types/                  # Shared types
├── prisma/
│   └── schema.prisma
├── docker-compose.yml
└── package.json
```

### Frontend (React) - Feature-Based Structure

```
cxup-frontend/
├── src/
│   ├── app/                    # App configuration
│   │   ├── providers/
│   │   ├── router/
│   │   └── store/
│   ├── core/                   # Core utilities
│   │   ├── api/
│   │   ├── auth/
│   │   ├── hooks/
│   │   ├── theme/
│   │   └── utils/
│   ├── features/               # Feature modules
│   │   ├── contacts/
│   │   │   ├── api/
│   │   │   ├── components/
│   │   │   ├── hooks/
│   │   │   ├── pages/
│   │   │   ├── types/
│   │   │   └── index.ts
│   │   ├── deals/
│   │   ├── activities/
│   │   └── dashboard/
│   ├── components/             # Shared components
│   │   ├── layout/
│   │   ├── ui/
│   │   └── feedback/
│   └── types/                  # Global types
├── public/
└── package.json
```

---

## 🎯 NESTJS BACKEND ARCHITECTURE

### Module Structure (Feature-Based)

```typescript
// apps/contact-service/src/contacts/contacts.module.ts
import { Module } from '@nestjs/common';
import { ContactsController } from './contacts.controller';
import { ContactsService } from './contacts.service';
import { ContactsRepository } from './contacts.repository';
import { DatabaseModule } from '@app/database';

@Module({
  imports: [DatabaseModule],
  controllers: [ContactsController],
  providers: [ContactsService, ContactsRepository],
  exports: [ContactsService],
})
export class ContactsModule {}
```

### Controller Pattern (Thin Controllers)

```typescript
// contacts.controller.ts
import { Controller, Get, Post, Put, Delete, Body, Param, Query, UseGuards } from '@nestjs/common';
import { ApiTags, ApiOperation, ApiBearerAuth } from '@nestjs/swagger';
import { ContactsService } from './contacts.service';
import { CreateContactDto, UpdateContactDto, ContactQueryDto } from './dto';
import { JwtAuthGuard } from '@app/common/guards';
import { CurrentUser, TenantId } from '@app/common/decorators';

@ApiTags('contacts')
@ApiBearerAuth()
@UseGuards(JwtAuthGuard)
@Controller('contacts')
export class ContactsController {
  constructor(private readonly contactsService: ContactsService) {}

  @Get()
  @ApiOperation({ summary: 'Get all contacts' })
  async findAll(
    @TenantId() companyId: number,
    @Query() query: ContactQueryDto,
  ) {
    return this.contactsService.findAll(companyId, query);
  }

  @Get(':pubkey')
  @ApiOperation({ summary: 'Get contact by pubkey' })
  async findOne(
    @TenantId() companyId: number,
    @Param('pubkey') pubkey: string,
  ) {
    return this.contactsService.findOne(companyId, pubkey);
  }

  @Post()
  @ApiOperation({ summary: 'Create contact' })
  async create(
    @TenantId() companyId: number,
    @CurrentUser('id') userId: number,
    @Body() dto: CreateContactDto,
  ) {
    return this.contactsService.create(companyId, userId, dto);
  }

  @Put(':pubkey')
  @ApiOperation({ summary: 'Update contact' })
  async update(
    @TenantId() companyId: number,
    @Param('pubkey') pubkey: string,
    @Body() dto: UpdateContactDto,
  ) {
    return this.contactsService.update(companyId, pubkey, dto);
  }

  @Delete(':pubkey')
  @ApiOperation({ summary: 'Delete contact' })
  async remove(
    @TenantId() companyId: number,
    @Param('pubkey') pubkey: string,
  ) {
    return this.contactsService.remove(companyId, pubkey);
  }
}
```

### Service Pattern (Business Logic)

```typescript
// contacts.service.ts
import { Injectable, NotFoundException } from '@nestjs/common';
import { ContactsRepository } from './contacts.repository';
import { CreateContactDto, UpdateContactDto, ContactQueryDto } from './dto';
import { EventEmitter2 } from '@nestjs/event-emitter';

@Injectable()
export class ContactsService {
  constructor(
    private readonly repository: ContactsRepository,
    private readonly eventEmitter: EventEmitter2,
  ) {}

  async findAll(companyId: number, query: ContactQueryDto) {
    const { skip, take, search, status } = query;
    
    const [data, total] = await Promise.all([
      this.repository.findMany(companyId, { skip, take, search, status }),
      this.repository.count(companyId, { search, status }),
    ]);

    return {
      data,
      meta: {
        total,
        page: Math.floor(skip / take) + 1,
        pageSize: take,
        totalPages: Math.ceil(total / take),
      },
    };
  }

  async findOne(companyId: number, pubkey: string) {
    const contact = await this.repository.findByPubkey(companyId, pubkey);
    
    if (!contact) {
      throw new NotFoundException('Contact not found');
    }

    return contact;
  }

  async create(companyId: number, userId: number, dto: CreateContactDto) {
    const contact = await this.repository.create({
      ...dto,
      companyId,
      ownerId: userId,
    });

    // Emit event for other services
    this.eventEmitter.emit('contact.created', {
      companyId,
      contactId: contact.id,
      pubkey: contact.pubkey,
    });

    return contact;
  }

  async update(companyId: number, pubkey: string, dto: UpdateContactDto) {
    const contact = await this.findOne(companyId, pubkey);
    
    const updated = await this.repository.update(contact.id, dto);

    this.eventEmitter.emit('contact.updated', {
      companyId,
      contactId: contact.id,
      pubkey: contact.pubkey,
      changes: dto,
    });

    return updated;
  }

  async remove(companyId: number, pubkey: string) {
    const contact = await this.findOne(companyId, pubkey);
    
    await this.repository.softDelete(contact.id);

    this.eventEmitter.emit('contact.deleted', {
      companyId,
      contactId: contact.id,
      pubkey: contact.pubkey,
    });

    return { message: 'Contact deleted successfully' };
  }
}
```

### Repository Pattern (Data Access)

```typescript
// contacts.repository.ts
import { Injectable } from '@nestjs/common';
import { PrismaService } from '@app/database';
import { Prisma } from '@prisma/client';

@Injectable()
export class ContactsRepository {
  constructor(private readonly prisma: PrismaService) {}

  async findMany(
    companyId: number,
    options: {
      skip?: number;
      take?: number;
      search?: string;
      status?: string;
    },
  ) {
    const { skip = 0, take = 20, search, status } = options;

    const where: Prisma.ContactWhereInput = {
      companyId,
      deletedAt: null,
      ...(status && { status }),
      ...(search && {
        OR: [
          { firstName: { contains: search, mode: 'insensitive' } },
          { lastName: { contains: search, mode: 'insensitive' } },
          { email: { contains: search, mode: 'insensitive' } },
        ],
      }),
    };

    return this.prisma.contact.findMany({
      where,
      skip,
      take,
      include: {
        account: true,
        owner: {
          select: { id: true, firstName: true, lastName: true },
        },
      },
      orderBy: { createdAt: 'desc' },
    });
  }

  async count(companyId: number, options: { search?: string; status?: string }) {
    const { search, status } = options;

    const where: Prisma.ContactWhereInput = {
      companyId,
      deletedAt: null,
      ...(status && { status }),
      ...(search && {
        OR: [
          { firstName: { contains: search, mode: 'insensitive' } },
          { lastName: { contains: search, mode: 'insensitive' } },
          { email: { contains: search, mode: 'insensitive' } },
        ],
      }),
    };

    return this.prisma.contact.count({ where });
  }

  async findByPubkey(companyId: number, pubkey: string) {
    return this.prisma.contact.findFirst({
      where: { companyId, pubkey, deletedAt: null },
      include: {
        account: true,
        owner: true,
        deals: true,
        activities: { take: 10, orderBy: { createdAt: 'desc' } },
      },
    });
  }

  async create(data: Prisma.ContactCreateInput) {
    return this.prisma.contact.create({ data });
  }

  async update(id: number, data: Prisma.ContactUpdateInput) {
    return this.prisma.contact.update({
      where: { id },
      data,
    });
  }

  async softDelete(id: number) {
    return this.prisma.contact.update({
      where: { id },
      data: { deletedAt: new Date() },
    });
  }
}
```

### DTO Pattern (Validation)

```typescript
// dto/create-contact.dto.ts
import { ApiProperty } from '@nestjs/swagger';
import { IsString, IsEmail, IsOptional, IsEnum, MinLength, MaxLength } from 'class-validator';

export class CreateContactDto {
  @ApiProperty({ example: 'John' })
  @IsString()
  @MinLength(2)
  @MaxLength(50)
  firstName: string;

  @ApiProperty({ example: 'Doe' })
  @IsString()
  @MinLength(2)
  @MaxLength(50)
  lastName: string;

  @ApiProperty({ example: 'john@example.com', required: false })
  @IsEmail()
  @IsOptional()
  email?: string;

  @ApiProperty({ example: '+1234567890', required: false })
  @IsString()
  @IsOptional()
  phone?: string;

  @ApiProperty({ example: 'VP of Sales', required: false })
  @IsString()
  @IsOptional()
  title?: string;

  @ApiProperty({ enum: ['ACTIVE', 'INACTIVE'], required: false })
  @IsEnum(['ACTIVE', 'INACTIVE'])
  @IsOptional()
  status?: string;
}

// dto/update-contact.dto.ts
import { PartialType } from '@nestjs/swagger';
import { CreateContactDto } from './create-contact.dto';

export class UpdateContactDto extends PartialType(CreateContactDto) {}

// dto/contact-query.dto.ts
import { ApiProperty } from '@nestjs/swagger';
import { IsOptional, IsInt, Min, Max, IsString, IsEnum } from 'class-validator';
import { Type } from 'class-transformer';

export class ContactQueryDto {
  @ApiProperty({ required: false, default: 0 })
  @IsOptional()
  @Type(() => Number)
  @IsInt()
  @Min(0)
  skip?: number = 0;

  @ApiProperty({ required: false, default: 20 })
  @IsOptional()
  @Type(() => Number)
  @IsInt()
  @Min(1)
  @Max(100)
  take?: number = 20;

  @ApiProperty({ required: false })
  @IsOptional()
  @IsString()
  search?: string;

  @ApiProperty({ enum: ['ACTIVE', 'INACTIVE'], required: false })
  @IsOptional()
  @IsEnum(['ACTIVE', 'INACTIVE'])
  status?: string;
}
```

---

## ⚛️ REACT FRONTEND ARCHITECTURE

### Feature Module Structure

```typescript
// src/features/contacts/
├── api/
│   └── index.ts              # API calls
├── components/
│   ├── ContactList.tsx
│   ├── ContactDetail.tsx
│   ├── ContactForm.tsx
│   └── ContactCard.tsx
├── hooks/
│   └── useContacts.ts        # Custom hooks
├── pages/
│   ├── ContactsPage.tsx
│   └── ContactDetailPage.tsx
├── types/
│   └── index.ts              # TypeScript types
└── index.ts                  # Public exports
```

### API Layer (Type-Safe)

```typescript
// src/features/contacts/api/index.ts
import { apiClient } from '@/core/api';
import { Contact, CreateContactDto, UpdateContactDto, ContactQuery } from '../types';

export const contactsApi = {
  getAll: async (params: ContactQuery) => {
    const { data } = await apiClient.get<{
      data: Contact[];
      meta: { total: number; page: number; pageSize: number };
    }>('/contacts', { params });
    return data;
  },

  getOne: async (pubkey: string) => {
    const { data } = await apiClient.get<Contact>(`/contacts/${pubkey}`);
    return data;
  },

  create: async (dto: CreateContactDto) => {
    const { data } = await apiClient.post<Contact>('/contacts', dto);
    return data;
  },

  update: async (pubkey: string, dto: UpdateContactDto) => {
    const { data } = await apiClient.put<Contact>(`/contacts/${pubkey}`, dto);
    return data;
  },

  delete: async (pubkey: string) => {
    const { data } = await apiClient.delete(`/contacts/${pubkey}`);
    return data;
  },
};
```

### Custom Hooks (TanStack Query)

```typescript
// src/features/contacts/hooks/useContacts.ts
import { useQuery, useMutation, useQueryClient } from '@tanstack/react-query';
import { contactsApi } from '../api';
import { ContactQuery, CreateContactDto, UpdateContactDto } from '../types';
import { toast } from 'react-hot-toast';

export const useContacts = (params: ContactQuery) => {
  return useQuery({
    queryKey: ['contacts', params],
    queryFn: () => contactsApi.getAll(params),
    staleTime: 5 * 60 * 1000, // 5 minutes
  });
};

export const useContact = (pubkey: string) => {
  return useQuery({
    queryKey: ['contacts', pubkey],
    queryFn: () => contactsApi.getOne(pubkey),
    enabled: !!pubkey,
  });
};

export const useCreateContact = () => {
  const queryClient = useQueryClient();

  return useMutation({
    mutationFn: contactsApi.create,
    onSuccess: () => {
      queryClient.invalidateQueries({ queryKey: ['contacts'] });
      toast.success('Contact created successfully');
    },
    onError: (error: any) => {
      toast.error(error.response?.data?.message || 'Failed to create contact');
    },
  });
};

export const useUpdateContact = () => {
  const queryClient = useQueryClient();

  return useMutation({
    mutationFn: ({ pubkey, data }: { pubkey: string; data: UpdateContactDto }) =>
      contactsApi.update(pubkey, data),
    onSuccess: (_, { pubkey }) => {
      queryClient.invalidateQueries({ queryKey: ['contacts'] });
      queryClient.invalidateQueries({ queryKey: ['contacts', pubkey] });
      toast.success('Contact updated successfully');
    },
    onError: (error: any) => {
      toast.error(error.response?.data?.message || 'Failed to update contact');
    },
  });
};

export const useDeleteContact = () => {
  const queryClient = useQueryClient();

  return useMutation({
    mutationFn: contactsApi.delete,
    onSuccess: () => {
      queryClient.invalidateQueries({ queryKey: ['contacts'] });
      toast.success('Contact deleted successfully');
    },
    onError: (error: any) => {
      toast.error(error.response?.data?.message || 'Failed to delete contact');
    },
  });
};
```

### Component Pattern (Presentational)

```typescript
// src/features/contacts/components/ContactList.tsx
import { useState } from 'react';
import { DataTable } from '@/components/ui';
import { useContacts, useDeleteContact } from '../hooks/useContacts';
import { ContactForm } from './ContactForm';
import { Contact } from '../types';

export const ContactList = () => {
  const [page, setPage] = useState(1);
  const [pageSize, setPageSize] = useState(20);
  const [search, setSearch] = useState('');
  const [formOpen, setFormOpen] = useState(false);
  const [selectedContact, setSelectedContact] = useState<Contact | null>(null);

  const { data, isLoading, error } = useContacts({
    skip: (page - 1) * pageSize,
    take: pageSize,
    search,
  });

  const deleteMutation = useDeleteContact();

  const columns = [
    { field: 'firstName', headerName: 'First Name', width: 150 },
    { field: 'lastName', headerName: 'Last Name', width: 150 },
    { field: 'email', headerName: 'Email', width: 200 },
    { field: 'phone', headerName: 'Phone', width: 150 },
    {
      field: 'actions',
      headerName: 'Actions',
      width: 150,
      renderCell: (params: any) => (
        <>
          <IconButton onClick={() => handleEdit(params.row)}>
            <EditIcon />
          </IconButton>
          <IconButton onClick={() => handleDelete(params.row.pubkey)}>
            <DeleteIcon />
          </IconButton>
        </>
      ),
    },
  ];

  const handleEdit = (contact: Contact) => {
    setSelectedContact(contact);
    setFormOpen(true);
  };

  const handleDelete = async (pubkey: string) => {
    if (confirm('Are you sure you want to delete this contact?')) {
      await deleteMutation.mutateAsync(pubkey);
    }
  };

  if (error) return <ErrorMessage error={error} />;

  return (
    <Box>
      <Box sx={{ mb: 2, display: 'flex', gap: 2 }}>
        <TextField
          placeholder="Search contacts..."
          value={search}
          onChange={(e) => setSearch(e.target.value)}
          sx={{ flex: 1 }}
        />
        <Button variant="contained" onClick={() => setFormOpen(true)}>
          Create Contact
        </Button>
      </Box>

      <DataTable
        columns={columns}
        rows={data?.data || []}
        loading={isLoading}
        pagination
        page={page}
        pageSize={pageSize}
        rowCount={data?.meta.total || 0}
        onPageChange={setPage}
        onPageSizeChange={setPageSize}
        getRowId={(row) => row.pubkey}
      />

      <ContactForm
        open={formOpen}
        onClose={() => {
          setFormOpen(false);
          setSelectedContact(null);
        }}
        contact={selectedContact}
      />
    </Box>
  );
};
```

### Form Component (React Hook Form + Zod)

```typescript
// src/features/contacts/components/ContactForm.tsx
import { useEffect } from 'react';
import { useForm } from 'react-hook-form';
import { zodResolver } from '@hookform/resolvers/zod';
import { z } from 'zod';
import { Dialog, DialogTitle, DialogContent, DialogActions } from '@mui/material';
import { useCreateContact, useUpdateContact } from '../hooks/useContacts';
import { Contact } from '../types';

const schema = z.object({
  firstName: z.string().min(2).max(50),
  lastName: z.string().min(2).max(50),
  email: z.string().email().optional(),
  phone: z.string().optional(),
  title: z.string().optional(),
  status: z.enum(['ACTIVE', 'INACTIVE']).default('ACTIVE'),
});

type FormData = z.infer<typeof schema>;

interface ContactFormProps {
  open: boolean;
  onClose: () => void;
  contact?: Contact | null;
}

export const ContactForm = ({ open, onClose, contact }: ContactFormProps) => {
  const createMutation = useCreateContact();
  const updateMutation = useUpdateContact();

  const {
    register,
    handleSubmit,
    formState: { errors },
    reset,
  } = useForm<FormData>({
    resolver: zodResolver(schema),
    defaultValues: {
      status: 'ACTIVE',
    },
  });

  useEffect(() => {
    if (contact) {
      reset(contact);
    }
  }, [contact, reset]);

  const onSubmit = async (data: FormData) => {
    if (contact) {
      await updateMutation.mutateAsync({ pubkey: contact.pubkey, data });
    } else {
      await createMutation.mutateAsync(data);
    }
    onClose();
    reset();
  };

  return (
    <Dialog open={open} onClose={onClose} maxWidth="sm" fullWidth>
      <DialogTitle>{contact ? 'Edit Contact' : 'Create Contact'}</DialogTitle>

      <form onSubmit={handleSubmit(onSubmit)}>
        <DialogContent sx={{ display: 'flex', flexDirection: 'column', gap: 2 }}>
          <TextField
            label="First Name"
            {...register('firstName')}
            error={!!errors.firstName}
            helperText={errors.firstName?.message}
          />

          <TextField
            label="Last Name"
            {...register('lastName')}
            error={!!errors.lastName}
            helperText={errors.lastName?.message}
          />

          <TextField
            label="Email"
            type="email"
            {...register('email')}
            error={!!errors.email}
            helperText={errors.email?.message}
          />

          <TextField
            label="Phone"
            {...register('phone')}
            error={!!errors.phone}
            helperText={errors.phone?.message}
          />

          <TextField
            label="Title"
            {...register('title')}
            error={!!errors.title}
            helperText={errors.title?.message}
          />

          <Select label="Status" {...register('status')} error={!!errors.status}>
            <MenuItem value="ACTIVE">Active</MenuItem>
            <MenuItem value="INACTIVE">Inactive</MenuItem>
          </Select>
        </DialogContent>

        <DialogActions>
          <Button onClick={onClose}>Cancel</Button>
          <Button
            type="submit"
            variant="contained"
            loading={createMutation.isPending || updateMutation.isPending}
          >
            {contact ? 'Update' : 'Create'}
          </Button>
        </DialogActions>
      </form>
    </Dialog>
  );
};
```

---

## 🎯 DEVELOPMENT WORKFLOW

### 1. Create New Feature (Backend)

```bash
# Generate NestJS module
nest g module contacts
nest g controller contacts
nest g service contacts

# Create repository
touch src/contacts/contacts.repository.ts

# Create DTOs
mkdir src/contacts/dto
touch src/contacts/dto/create-contact.dto.ts
touch src/contacts/dto/update-contact.dto.ts
touch src/contacts/dto/contact-query.dto.ts
```

### 2. Create New Feature (Frontend)

```bash
# Create feature folder
mkdir -p src/features/contacts/{api,components,hooks,pages,types}

# Create files
touch src/features/contacts/api/index.ts
touch src/features/contacts/hooks/useContacts.ts
touch src/features/contacts/types/index.ts
touch src/features/contacts/components/ContactList.tsx
touch src/features/contacts/pages/ContactsPage.tsx
```

### 3. Development Checklist

```
Backend:
✅ Create Prisma schema
✅ Generate migration
✅ Create module, controller, service, repository
✅ Create DTOs with validation
✅ Add Swagger documentation
✅ Write unit tests
✅ Write integration tests

Frontend:
✅ Create API layer
✅ Create custom hooks (TanStack Query)
✅ Create components
✅ Create pages
✅ Add routing
✅ Write component tests
```

---

## 📊 BEST PRACTICES

### Backend
```
1. Thin controllers, fat services
2. Repository pattern for data access
3. DTO validation with class-validator
4. Event-driven architecture
5. Dependency injection
6. Unit test coverage > 80%
7. API documentation with Swagger
8. Error handling with filters
9. Logging with Winston
10. Multi-tenancy with guards
```

### Frontend
```
1. Feature-based folder structure
2. TanStack Query for server state
3. React Hook Form + Zod for forms
4. Component composition
5. Custom hooks for reusability
6. TypeScript strict mode
7. Error boundaries
8. Loading states
9. Optimistic updates
10. Accessibility (ARIA)
```

---

**Document Version**: 1.0  
**Last Updated**: 2024  
**Status**: Development Ready ✅
