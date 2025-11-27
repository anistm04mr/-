import { useState } from "react";
import { Book, Search, BookMarked, Moon, Sun } from "lucide-react";
import { Button } from "@/components/ui/button";
import { Input } from "@/components/ui/input";
import SurahList from "@/components/SurahList";
import { useTheme } from "@/hooks/use-theme";

const Index = () => {
  const [searchQuery, setSearchQuery] = useState("");
  const { theme, toggleTheme } = useTheme();

  return (
    <div className="min-h-screen bg-gradient-hero">
      {/* Header */}
      <header className="sticky top-0 z-50 bg-card/80 backdrop-blur-lg border-b border-border shadow-soft">
        <div className="container mx-auto px-4 py-4">
          <div className="flex items-center justify-between">
            <div className="flex items-center gap-3">
              <div className="bg-gradient-primary p-2 rounded-lg shadow-soft">
                <Book className="w-6 h-6 text-primary-foreground" />
              </div>
              <h1 className="text-2xl font-bold bg-gradient-primary bg-clip-text text-transparent">
                القرآن الكريم
              </h1>
            </div>
            
            <div className="flex items-center gap-2">
              <Button
                variant="ghost"
                size="icon"
                onClick={toggleTheme}
                className="rounded-full hover:bg-secondary"
              >
                {theme === "dark" ? (
                  <Sun className="w-5 h-5" />
                ) : (
                  <Moon className="w-5 h-5" />
                )}
              </Button>
              <Button variant="ghost" size="icon" className="rounded-full hover:bg-secondary">
                <BookMarked className="w-5 h-5" />
              </Button>
            </div>
          </div>
        </div>
      </header>

      {/* Hero Section */}
      <section className="container mx-auto px-4 py-12">
        <div className="text-center max-w-3xl mx-auto mb-12">
          <div className="mb-6">
            <div className="inline-block bg-gradient-accent p-4 rounded-2xl shadow-card mb-6">
              <Book className="w-16 h-16 text-accent-foreground" />
            </div>
          </div>
          <h2 className="text-4xl md:text-5xl font-bold mb-4 bg-gradient-primary bg-clip-text text-transparent">
            بسم الله الرحمن الرحيم
          </h2>
          <p className="text-lg text-muted-foreground mb-8">
            اقرأ القرآن الكريم بتصميم حديث وجميل
          </p>
          
          {/* Search Bar */}
          <div className="relative max-w-xl mx-auto">
            <Search className="absolute right-4 top-1/2 transform -translate-y-1/2 text-muted-foreground w-5 h-5" />
            <Input
              type="text"
              placeholder="ابحث في القرآن الكريم..."
              value={searchQuery}
              onChange={(e) => setSearchQuery(e.target.value)}
              className="pr-12 py-6 text-lg rounded-2xl border-2 focus:border-primary shadow-soft"
            />
          </div>
        </div>

        {/* Quick Stats */}
        <div className="grid grid-cols-2 md:grid-cols-4 gap-4 mb-12">
          <div className="bg-card rounded-2xl p-6 text-center shadow-card hover:shadow-soft transition-shadow">
            <div className="text-3xl font-bold text-primary mb-2">114</div>
            <div className="text-sm text-muted-foreground">سورة</div>
          </div>
          <div className="bg-card rounded-2xl p-6 text-center shadow-card hover:shadow-soft transition-shadow">
            <div className="text-3xl font-bold text-primary mb-2">6236</div>
            <div className="text-sm text-muted-foreground">آية</div>
          </div>
          <div className="bg-card rounded-2xl p-6 text-center shadow-card hover:shadow-soft transition-shadow">
            <div className="text-3xl font-bold text-primary mb-2">30</div>
            <div className="text-sm text-muted-foreground">جزء</div>
          </div>
          <div className="bg-card rounded-2xl p-6 text-center shadow-card hover:shadow-soft transition-shadow">
            <div className="text-3xl font-bold text-primary mb-2">604</div>
            <div className="text-sm text-muted-foreground">صفحة</div>
          </div>
        </div>

        {/* Surah List */}
        <SurahList searchQuery={searchQuery} />
      </section>
    </div>
  );
};

export default Index;
